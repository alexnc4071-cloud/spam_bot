import asyncio
import sys
import logging
import socket
from aiogram import Bot, Dispatcher, types
from aiogram.filters import Command
from aiogram.types import InlineKeyboardMarkup, InlineKeyboardButton
from aiogram.client.default import DefaultBotProperties

if sys.platform == "win32":
    asyncio.set_event_loop_policy(asyncio.WindowsSelectorEventLoopPolicy())

try:
    socket.setdefaulttimeout(10)
except:
    pass

# ================= НАСТРОЙКИ =================
BOT_TOKEN = "тут типа токен" 
# ============================================

logging.basicConfig(level=logging.INFO)

from aiogram.client.telegram import TelegramAPIServer

server = TelegramAPIServer.from_base("https://telegram.dog")
bot = Bot(token=BOT_TOKEN, server=server, default=DefaultBotProperties())
dp = Dispatcher()


#КОМАНДЫ
@dp.message(Command("start"))
async def cmd_start(message: types.Message):
    await message.answer(
        "👋 Привет! Я бот-модератор.\n"
        "Используй /next, чтобы получить сообщение на проверку.\n"
        "Используй /rules, чтобы посмотреть правила."
    )

@dp.message(Command("next"))
async def cmd_next(message: types.Message):
    task_id = "1999113895"
    task_text = "Купите наш курс по биткоину! Ссылка: t.me/crypto_course"
    task_sender = "🇷🇺 Россия, Иван Петров, @ivan_petrov"
    task_source = "Crypto Group @crypto_chat"

    kb = InlineKeyboardMarkup(inline_keyboard=[
        [InlineKeyboardButton(text="✅ НЕТ", callback_data=f"no_{task_id}"),
         InlineKeyboardButton(text="🔥 СПАМ", callback_data=f"spam_{task_id}")]
    ])

    await message.answer(f"📝 {task_text}")
    await message.answer(
        f"#r{task_id}\n"
        f"Source: {task_source}\n"
        f"Sender: {task_sender}",
        reply_markup=kb
    )


@dp.callback_query()
async def handle_vote(call: types.CallbackQuery):
    data = call.data
    verdict = "СПАМ" if data.startswith("spam") else "НЕ СПАМ"
    task_id = data.split('_')[1]
    await call.message.edit_text(f"✅ Ты проголосовал: {verdict} для #{task_id}")
    await call.answer()

@dp.message(Command("rules"))
async def cmd_rules(message: types.Message):
    rules = (
        "🚨 **ПРАВИЛА**\n\n"
        "🔥 **СПАМ** — если:\n"
        "• Реклама товаров/услуг\n"
        "• Мошенничество\n"
        "• Вредоносные файлы\n\n"
        "🟢 **НЕ СПАМ** — если:\n"
        "• Обычный текст\n"
        "• Файлы без рекламы\n"
        "• Контакты"
    )
    await message.answer(rules, parse_mode="Markdown")

@dp.message(Command("stats"))
async def cmd_stats(message: types.Message):
    await message.answer("📊 Пока статистики нет. Это тестовая версия.")


async def main():
    print("🚀 Бот запущен!")
    await dp.start_polling(bot)


if __name__ == "__main__":
    asyncio.run(main())
