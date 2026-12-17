import os
import random
import asyncio
from dataclasses import dataclass, field
from datetime import date

import aiosqlite
from aiogram import Bot, Dispatcher, types
from aiogram.filters import Command, CommandStart
from aiogram.types import InlineKeyboardMarkup, InlineKeyboardButton
from fastapi import FastAPI
from aiogram_webhook import FastAPIAdapter, SingleBotEngine
from aiogram_webhook.route import Route

# ======================
# ДАННЫЕ И МОДЕЛИ (без изменений)
# ======================

DB_PATH = "futbik.db"

RARITY_WEIGHTS = {"common": 60, "rare": 30, "epic": 10}
RARITY_PRICE = {"common": 50, "rare": 150, "epic": 400}

ERAS = {
    "classic": {"title": "Классика", "bonus": 4, "desc": "+4 очка за 2+ карты эпохи в раунде"},
    "modern":  {"title": "Современность", "bonus": 3, "desc": "+3 очка за 2+ карты эпохи в раунде"},
    "legend":  {"title": "Легенды", "bonus": 5, "desc": "+5 очков за 2+ карты эпохи в раунде"},
}

@dataclass
class Card:
    name: str
    power: int
    rarity: str = "common"
    era: str = "classic"
    link: str | None = None

CARDS = [
    Card("Зобнин", 6, "common", "modern"),
    Card("Солари", 7, "common", "modern", "Угальде"),
    Card("Угальде", 8, "rare", "modern", "Солари"),
    Card("Барко", 9, "rare", "modern"),
    Card("Титов", 10, "epic", "classic", "Тихонов"),
    Card("Тихонов", 9, "epic", "classic", "Титов"),
    Card("Романцев", 9, "epic", "legend"),
    Card("Черенков", 8, "rare", "legend"),
    Card("Родионов", 7, "common", "legend"),
]
CARD_BY_NAME = {c.name: c for c in CARDS}

@dataclass
class Task:
    id: str
    title: str
    reward: int
    goal: int
    repeatable: bool = False

TASKS = [
    Task("first_win", "Выиграй первый матч", 100, 1),
    Task("win_3", "Выиграй 3 матча", 150, 3, repeatable=True),
    Task("buy_pack", "Купи первый набор", 50, 1),
    Task("collect_10", "Собери 10 карт", 80, 10),
]
TASK_BY_ID = {t.id: t for t in TASKS}

DAILY_POOL = [
    Task("d_play_2", "Сыграй 2 матча", 60, 2),
    Task("d_win_1", "Выиграй 1 матч", 80, 1),
    Task("d_buy_card", "Купи карту в магазине", 50, 1),
    Task("d_claim_task", "Забери награду за задание", 40, 1),
    Task("d_play_3", "Сыграй 3 матча", 90, 3),
]
DAILY_BY_ID = {t.id: t for t in DAILY_POOL}

MATCH_REWARD_WIN = 30
MATCH_REWARD_LOSS = 10
PACK_PRICE = 200

@dataclass
class Player:
    user_id: int
    coins: int = 300
    era: str = "classic"
    progress: dict[str, int] = field(default_factory=dict)
    claimed: set[str] = field(default_factory=set)

games: dict[int, dict] = {}

# ======================
# БАЗА ДАННЫХ (без изменений)
# ======================

async def init_db():
    async with aiosqlite.connect(DB_PATH) as db:
        await db.execute("""
            CREATE TABLE IF NOT EXISTS players (
                user_id INTEGER PRIMARY KEY,
                coins INTEGER NOT NULL DEFAULT 300,
                era TEXT NOT NULL DEFAULT 'classic'
            )
        """)
        await db.execute("""
            CREATE TABLE IF NOT EXISTS collection (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                user_id INTEGER NOT NULL,
                card_name TEXT NOT NULL
            )
        """)
        await db.execute("""
            CREATE TABLE IF NOT EXISTS progress (
                user_id INTEGER NOT NULL,
                task_id TEXT NOT NULL,
                value INTEGER NOT NULL DEFAULT 0,
                PRIMARY KEY (user_id, task_id)
            )
        """)
        await db.execute("""
            CREATE TABLE IF NOT EXISTS claimed (
                user_id INTEGER NOT NULL,
                task_id TEXT NOT NULL,
                PRIMARY KEY (user_id, task_id)
            )
        """)
        await db.execute("""
            CREATE TABLE IF NOT EXISTS daily (
                user_id INTEGER NOT NULL,
                date TEXT NOT NULL,
                task_id TEXT NOT NULL,
                value INTEGER NOT NULL DEFAULT 0,
                claimed INTEGER NOT NULL DEFAULT 0,
                PRIMARY KEY (user_id, date, task_id)
            )
        """)
        await db.commit()

async def get_or_create_player(user_id: int) -> Player:
    async with aiosqlite.connect(DB_PATH) as db:
        cur = await db.execute("SELECT coins, era FROM players WHERE user_id = ?", (user_id,))
        row = await cur.fetchone()
        if not row:
            era = random.choice(list(ERAS.keys()))
            await db.execute(
                "INSERT INTO players (user_id, coins, era) VALUES (?, ?, ?)",
                (user_id, 300, era),
            )
            era_cards = [c for c in CARDS if c.era == era]
            for _ in range(5):
                card = random.choice(era_cards) if era_cards else random.choice(CARDS)
                await db.execute(
                    "INSERT INTO collection (user_id, card_name) VALUES (?, ?)",
                    (user_id, card.name),
                )
            await db.commit()
            coins = 300
        else:
            coins, era = row[0], row[1]

        cur = await db.execute("SELECT task_id, value FROM progress WHERE user_id = ?", (user_id,))
        progress = {tid: val for tid, val in await cur.fetchall()}

        cur = await db.execute("SELECT task_id FROM claimed WHERE user_id = ?", (user_id,))
        claimed = {tid for (tid,) in await cur.fetchall()}

    return Player(user_id=user_id, coins=coins, era=era, progress=progress, claimed=claimed)

async def set_era(user_id: int, era: str):
    async with aiosqlite.connect(DB_PATH) as db:
        await db.execute("UPDATE players SET era = ? WHERE user_id = ?", (era, user_id))
        await db.commit()

async def add_coins(user_id: int, amount: int):
    async with aiosqlite.connect(DB_PATH) as db:
        await db.execute("UPDATE players SET coins = coins + ? WHERE user_id = ?", (amount, user_id))
        await db.commit()

async def add_card(user_id: int, card_name: str):
    async with aiosqlite.connect(DB_PATH) as db:
        await db.execute(
            "INSERT INTO collection (user_id, card_name) VALUES (?, ?)",
            (user_id, card_name),
        )
        await db.commit()

async def get_collection_names(user_id: int) -> list[str]:
    async with aiosqlite.connect(DB_PATH) as db:
        cur = await db.execute("SELECT card_name FROM collection WHERE user_id = ?", (user_id,))
        return [name for (name,) in await cur.fetchall()]

async def set_progress(user_id: int, task_id: str, value: int):
    async with aiosqlite.connect(DB_PATH) as db:
        await db.execute("""
            INSERT INTO progress (user_id, task_id, value) VALUES (?, ?, ?)
            ON CONFLICT(user_id, task_id) DO UPDATE SET value = excluded.value
        """, (user_id, task_id, value))
        await db.commit()

async def mark_claimed(user_id: int, task_id: str):
    async with aiosqlite.connect(DB_PATH) as db:
        await db.execute(
            "INSERT OR IGNORE INTO claimed (user_id, task_id) VALUES (?, ?)",
            (user_id, task_id),
        )
        await db.commit()

# --- Ежедневные ---

async def ensure_daily(user_id: int) -> list[Task]:
    today = date.today().isoformat()
    async with aiosqlite.connect(DB_PATH) as db:
        cur = await db.execute(
            "SELECT task_id FROM daily WHERE user_id = ? AND date = ?",
            (user_id, today),
        )
        existing = [row[0] for row in await cur.fetchall()]
        if not existing:
            chosen = random.sample(DAILY_POOL, 3)
            for t in chosen:
                await db.execute(
                    "INSERT INTO daily (user_id, date, task_id, value, claimed) VALUES (?, ?, ?, 0, 0)",
                    (user_id, today, t.id),
                )
            await db.commit()
            existing = [t.id for t in chosen]
    return [DAILY_BY_ID[tid] for tid in existing if tid in DAILY_BY_ID]

async def get_daily_progress(user_id: int) -> dict[str, tuple[int, bool]]:
    today = date.today().isoformat()
    async with aiosqlite.connect(DB_PATH) as db:
        cur = await db.execute(
            "SELECT task_id, value, claimed FROM daily WHERE user_id = ? AND date = ?",
            (user_id, today),
        )
        return {tid: (val, bool(cl)) for tid, val, cl in await cur.fetchall()}

async def track_daily(user_id: int, event: str, amount: int = 1) -> list[str]:
    await ensure_daily(user_id)
    today = date.today().isoformat()
    prog = await get_daily_progress(user_id)
    ready = []
    async with aiosqlite.connect(DB_PATH) as db:
        for tid, (val, claimed) in prog.items():
            t = DAILY_BY_ID.get(tid)
            if not t or t.id != event or claimed:
                continue
            new_val = val + amount
            await db.execute(
                "UPDATE daily SET value = ? WHERE user_id = ? AND date = ? AND task_id = ?",
                (new_val, user_id, today, tid),
            )
            if new_val >= t.goal:
                ready.append(tid)
        await db.commit()
    return ready

async def claim_daily(user_id: int, task_id: str) -> int:
    task = DAILY_BY_ID.get(task_id)
    if not task:
        return 0
    today = date.today().isoformat()
    prog = await get_daily_progress(user_id)
    val, claimed = prog.get(task_id, (0, False))
    if claimed or val < task.goal:
        return 0
    async with aiosqlite.connect(DB_PATH) as db:
        await db.execute(
            "UPDATE daily SET claimed = 1 WHERE user_id = ? AND date = ? AND task_id = ?",
            (user_id, today, task_id),
        )
        await db.commit()
    await add_coins(user_id, task.reward)
    return task.reward

# ======================
# ЗАДАНИЯ
# ======================

async def track(user_id: int, event: str, amount: int = 1) -> list[str]:
    p = await get_or_create_player(user_id)
    ready = []
    for t in TASKS:
        if t.id != event:
            continue
        new_val = p.progress.get(t.id, 0) + amount
        await set_progress(user_id, t.id, new_val)
        if new_val >= t.goal and t.id not in p.claimed:
            ready.append(t.id)
    return ready

async def claim_task(user_id: int, task_id: str) -> int:
    p = await get_or_create_player(user_id)
    task = TASK_BY_ID.get(task_id)
    if not task:
        return 0
    if p.progress.get(task_id, 0) < task.goal:
        return 0
    if not task.repeatable and task_id in p.claimed:
        return 0
    await add_coins(user_id, task.reward)
    if task.repeatable:
        await set_progress(user_id, task_id, 0)
    else:
        await mark_claimed(user_id, task_id)
    return task.reward

# ======================
# МАГАЗИН
# ======================

async def buy_pack(user_id: int) -> list[Card] | None:
    p = await get_or_create_player(user_id)
    if p.coins < PACK_PRICE:
        return None
    await add_coins(user_id, -PACK_PRICE)
    pack = random.choices(
        CARDS,
        weights=[RARITY_WEIGHTS[c.rarity] for c in CARDS],
        k=5,
    )
    for c in pack:
        await add_card(user_id, c.name)
    await track(user_id, "buy_pack")
    await track(user_id, "collect_10", amount=len(pack))
    await track_daily(user_id, "d_buy_card")
    return pack

async def buy_card(user_id: int, card_name: str) -> Card | None:
    p = await get_or_create_player(user_id)
    card = CARD_BY_NAME.get(card_name)
    if not card:
        return None
    price = RARITY_PRICE[card.rarity]
    if p.coins < price:
        return None
    await add_coins(user_id, -price)
    await add_card(user_id, card.name)
    await track(user_id, "collect_10")
    await track_daily(user_id, "d_buy_card")
    return card

# ======================
# МАТЧ
# ======================

async def new_game(user_id: int):
    names = await get_collection_names(user_id)
    deck = [CARD_BY_NAME[n] for n in names if n in CARD_BY_NAME]
    if len(deck) < 5:
        deck = random.choices(CARDS, k=5)
    games[user_id] = {
        "deck": deck,
        "hand": random.sample(deck, min(3, len(deck))),
        "wins": 0,
        "losses": 0,
    }

def round_bonus(played: list[Card], era: str) -> int:
    if len(played) >= 2 and sum(1 for c in played if c.era == era) >= 2:
        return ERAS[era]["bonus"]
    return 0

async def finish_match(user_id: int, won: bool) -> str:
    reward = MATCH_REWARD_WIN if won else MATCH_REWARD_LOSS
    await add_coins(user_id, reward)

    ready = []
    if won:
        ready += await track(user_id, "first_win")
        ready += await track(user_id, "win_3")
    await track_daily(user_id, "d_play_2")
    await track_daily(user_id, "d_play_3")
    if won:
        await track_daily(user_id, "d_win_1")

    p = await get_or_create_player(user_id)
    lines = [f"💰 Награда за матч: +{reward} монет (всего: {p.coins})"]
    if ready:
        lines.append("📋 Доступны задания: " + ", ".join(ready))
    return "\n".join(lines)

# ======================
# КЛАВИАТУРЫ
# ======================

def deck_kb(user_id: int) -> InlineKeyboardMarkup:
    game = games[user_id]
    buttons = [
        [InlineKeyboardButton(f"{c.name} ({c.power})", callback_data=f"play:{i}")]
        for i, c in enumerate(game["hand"])
    ]
    return InlineKeyboardMarkup(inline_keyboard=buttons)

def shop_kb() -> InlineKeyboardMarkup:
    return InlineKeyboardMarkup(inline_keyboard=[
        [InlineKeyboardButton(f"🎁 Набор из 5 карт — {PACK_PRICE} монет", callback_data="shop:pack")],
        *[
            [InlineKeyboardButton(
                f"{c.name} ({c.rarity}, {c.era}) — {RARITY_PRICE[c.rarity]}",
                callback_data=f"shop:card:{c.name}",
            )]
            for c in CARDS
        ],
    ])

def tasks_kb(p: Player) -> InlineKeyboardMarkup:
    buttons = []
    for t in TASKS:
        prog = p.progress.get(t.id, 0)
        can_claim = prog >= t.goal and (t.repeatable or t.id not in p.claimed)
        if can_claim:
            buttons.append([InlineKeyboardButton(
                f"✅ Забрать: {t.title} (+{t.reward})",
                callback_data=f"task:{t.id}",
            )])
        else:
            status = "✔" if t.id in p.claimed else f"{min(prog, t.goal)}/{t.goal}"
            buttons.append([InlineKeyboardButton(
                f"{t.title} — {status}",
                callback_data="noop",
            )])
    return InlineKeyboardMarkup(inline_keyboard=buttons)

def daily_kb(prog: dict[str, tuple[int, bool]]) -> InlineKeyboardMarkup:
    buttons = []
    for tid, (val, claimed) in prog.items():
        t = DAILY_BY_ID.get(tid)
        if not t:
            continue
        if claimed:
            buttons.append([InlineKeyboardButton(
                f"✔ {t.title} — получено",
                callback_data="noop",
            )])
        elif val >= t.goal:
            buttons.append([InlineKeyboardButton(
                f"✅ Забрать: {t.title} (+{t.reward})",
                callback_data=f"daily:{t.id}",
            )])
        else:
            buttons.append([InlineKeyboardButton(
                f"{t.title} — {val}/{t.goal}",
                callback_data="noop",
            )])
    return InlineKeyboardMarkup(inline_keyboard=buttons)

def era_kb() -> InlineKeyboardMarkup:
    buttons = [
        [InlineKeyboardButton(
            f"{v['title']} — {v['desc']}",
            callback_data=f"era:{k}",
        )]
        for k, v in ERAS.items()
    ]
    return InlineKeyboardMarkup(inline_keyboard=buttons)

# ======================
# ХЕНДЛЕРЫ (без изменений)
# ======================

dp = Dispatcher()

@dp.message(CommandStart())
async def start(msg: types.Message):
    p = await get_or_create_player(msg.from_user.id)
    await new_game(msg.from_user.id)
    await msg.answer(
        f"⚽ *Футбик-прототип*\n"
        f"Твоя эпоха: *{ERAS[p.era]['title']}* ({ERAS[p.era]['desc']})\n"
        f"Команды: /shop — магазин, /tasks — задания, /daily — ежедневные, "
        f"/collection — коллекция, /era — сменить эпоху\n\n"
        f"Выбери карту для первого раунда:",
        reply_markup=deck_kb(msg.from_user.id),
        parse_mode="Markdown",
    )

@dp.message(Command("shop"))
async def shop(msg: types.Message):
    p = await get_or_create_player(msg.from_user.id)
    await msg.answer(f"🛒 Магазин\nМонет: {p.coins}", reply_markup=shop_kb())

@dp.message(Command("tasks"))
async def tasks(msg: types.Message):
    p = await get_or_create_player(msg.from_user.id)
    await msg.answer(f"📋 Задания\nМонет: {p.coins}", reply_markup=tasks_kb(p))

@dp.message(Command("daily"))
async def daily_cmd(msg: types.Message):
    p = await get_or_create_player(msg.from_user.id)
    await ensure_daily(msg.from_user.id)
    prog = await get_daily_progress(msg.from_user.id)
    await msg.answer(
        f"📅 Ежедневные задания\nМонет: {p.coins}",
        reply_markup=daily_kb(prog),
    )

@dp.message(Command("collection"))
async def collection(msg: types.Message):
    p = await get_or_create_player(msg.from_user.id)
    names = await get_collection_names(msg.from_user.id)
    counts: dict[str, int] = {}
    for n in names:
        counts[n] = counts.get(n, 0) + 1
    text = "📚 Коллекция:\n" + "\n".join(
        f"{name} ×{cnt}" for name, cnt in sorted(counts.items())
    )
    text += f"\n\n💰 Монет: {p.coins}\n🏛 Эпоха: {ERAS[p.era]['title']}"
    await msg.answer(text)

@dp.message(Command("era"))
async def era_cmd(msg: types.Message):
    p = await get_or_create_player(msg.from_user.id)
    await msg.answer(
        f"🏛 Текущая эпоха: {ERAS[p.era]['title']}\nВыбери новую:",
        reply_markup=era_kb(),
    )

@dp.callback_query(lambda c: c.data.startswith("era:"))
async def era_cb(cb: types.CallbackQuery):
    era = cb.data.split(":")[1]
    if era not in ERAS:
        await cb.answer("Неизвестная эпоха")
        return
    await set_era(cb.from_user.id, era)
    await cb.message.edit_text(
        f"🏛 Эпоха изменена на *{ERAS[era]['title']}*\n{ERAS[era]['desc']}",
        parse_mode="Markdown",
    )
    await cb.answer()

@dp.callback_query(lambda c: c.data.startswith("shop:"))
async def shop_cb(cb: types.CallbackQuery):
    parts = cb.data.split(":")
    if parts[1] == "pack":
        pack = await buy_pack(cb.from_user.id)
        if not pack:
            await cb.answer("Не хватает монет")
            return
        p = await get_or_create_player(cb.from_user.id)
        names = ", ".join(f"{c.name} ({c.rarity}, {c.era})" for c in pack)
        await cb.message.answer(f"📦 Ты получил: {names}\nМонет осталось: {p.coins}")
    elif parts[1] == "card":
        card = await buy_card(cb.from_user.id, parts[2])
        if not card:
            await cb.answer("Не хватает монет или карта не найдена")
            return
        p = await get_or_create_player(cb.from_user.id)
        await cb.message.answer(f"✅ Куплено: {card.name}\nМонет осталось: {p.coins}")
    await cb.answer()

@dp.callback_query(lambda c: c.data.startswith("task:"))
async def task_cb(cb: types.CallbackQuery):
    reward = await claim_task(cb.from_user.id, cb.data.split(":")[1])
    if not reward:
        await cb.answer("Награда недоступна")
        return
    await track_daily(cb.from_user.id, "d_claim_task")
    p = await get_or_create_player(cb.from_user.id)
    await cb.message.edit_text(
        f"📋 Задания\nМонет: {p.coins}",
        reply_markup=tasks_kb(p),
    )
    await cb.answer(f"+{reward} монет")

@dp.callback_query(lambda c: c.data.startswith("daily:"))
async def daily_cb(cb: types.CallbackQuery):
    reward = await claim_daily(cb.from_user.id, cb.data.split(":")[1])
    if not reward:
        await cb.answer("Награда недоступна")
        return
    p = await get_or_create_player(cb.from_user.id)
    prog = await get_daily_progress(cb.from_user.id)
    await cb.message.edit_text(
        f"📅 Ежедневные задания\nМонет: {p.coins}",
        reply_markup=daily_kb(prog),
    )
    await cb.answer(f"+{reward} монет")

@dp.callback_query(lambda c: c.data == "noop")
async def noop_cb(cb: types.CallbackQuery):
    await cb.answer()

@dp.callback_query(lambda c: c.data.startswith("play:"))
async def play_card(cb: types.CallbackQuery):
    user_id = cb.from_user.id
    game = games.get(user_id)
    if not game:
        await cb.answer("Игра не найдена. Напиши /start")
        return

    p = await get_or_create_player(user_id)
    idx = int(cb.data.split(":")[1])
    player_card = game["hand"].pop(idx)
    bot_card = random.choice(CARDS)

    player_score = player_card.power
    if player_card.link:
        for c in game["hand"]:
            if c.name == player_card.link:
                player_score += player_card.power
                break
    round_cards = [player_card]
    for c in game["hand"]:
        if c.era == p.era:
            round_cards.append(c)
            break
    player_score += round_bonus(round_cards, p.era)

    bot_score = bot_card.power

    if player_score > bot_score:
        game["wins"] += 1
    elif player_score < bot_score:
        game["losses"] += 1

    text = (
        f"🃏 Ты сыграл: *{player_card.name}* ({player_score} очк.)\n"
        f"🤖 Бот сыграл: *{bot_card.name}* ({bot_score} очк.)\n\n"
        f"Счёт матча: ты {game['wins']} — бот {game['losses']}"
    )

    if game["wins"] >= 2:
        bonus = await finish_match(user_id, won=True)
        text += f"\n\n🏆 *Ты выиграл матч!*\n{bonus}\nНапиши /start для новой игры."
        await cb.message.edit_text(text, parse_mode="Markdown")
        games.pop(user_id, None)
    elif game["losses"] >= 2:
        bonus = await finish_match(user_id, won=False)
        text += f"\n\n❌ *Бот выиграл матч.*\n{bonus}\nНапиши /start для новой игры."
        await cb.message.edit_text(text, parse_mode="Markdown")
        games.pop(user_id, None)
    else:
        if not game["hand"]:
            game["hand"] = random.sample(game["deck"], min(3, len(game["deck"])))
        await cb.message.edit_text(
            text + "\n\nВыбери следующую карту:",
            reply_markup=deck_kb(user_id),
            parse_mode="Markdown",
        )
    await cb.answer()

# ======================
# ЗАПУСК WEBHOOK (НОВОЕ)
# ======================

BOT_TOKEN = os.environ["TELEGRAM_BOT_TOKEN"]
WEBHOOK_BASE_URL = os.environ["WEBHOOK_URL"]  # например https://futbik-bot.onrender.com

bot = Bot(token=BOT_TOKEN)

engine = SingleBotEngine(
    dp,
    bot,
    web=FastAPIAdapter(),
    route=Route(base_url=WEBHOOK_BASE_URL, path="/webhook"),
)

app = FastAPI()

@app.get("/health")
async def health():
    return {"status": "ok"}

engine.register(app)

@app.on_event("startup")
async def on_startup():
    await init_db()
    await engine.set_webhook()

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=int(os.environ.get("PORT", 8000)))
