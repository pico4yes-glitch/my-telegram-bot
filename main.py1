import asyncio
import logging
import random
from aiogram import Bot, Dispatcher, types, F
from aiogram.filters import CommandStart
from aiogram.types import KeyboardButton, ReplyKeyboardMarkup
from aiogram.enums import DiceEmoji

# Botingiz tokeni (O'zgartirish shart emas, chunki Render'da ENV qilib qo'yishimiz mumkin)
BOT_TOKEN = "8687109547:AAHB2Z0_bxyHjuiA4OjZ_qmwb2Sf5if-oFE"

# ID raqamlari
YANGI_RASM_ID = "AgACAgIAAxkBAAMSak26tJdraVoWFAn7jOmOl971Xl0AAmkXaxvnOXFKelnVZpnQAzgBAAMCAAN4AAM8BA"
XOJIAKBAR_PHOTO_ID = "AgACAgIAAxkBAAMoak28DAKKR6L4B0hNlexoz6FrWNwAAmoXaxvnOXFKBW6svcC6-oEBAAMCAAN5AAM8BA"
MENING_VIDEO_ID = "BAACAgIAAxkBAAPpak8kV1r__Vs7dhtK2xXBMe0MQ_4AAqyeAAM9eUrlJx_ziAPdiTwE"

logging.basicConfig(level=logging.INFO)
bot = Bot(token=BOT_TOKEN)
dp = Dispatcher()

# Menyu
def get_main_menu():
    keyboard = [
        [KeyboardButton(text="🔄 Start")],
        [KeyboardButton(text="Rasm"), KeyboardButton(text="ko'rma")],
        [KeyboardButton(text="🎲 Tasodifiy O'yin"), KeyboardButton(text="🌤 Ob-havo (Andijon)")],
        [KeyboardButton(text="🇺🇿 O'zbekiston O'yinlari ⚽️"), KeyboardButton(text="🎥 Maxsus Video")]
    ]
    return ReplyKeyboardMarkup(keyboard=keyboard, resize_keyboard=True)

# Start
@dp.message(CommandStart())
@dp.message(F.text == "🔄 Start")
async def start_command(message: types.Message):
    await message.answer("Assalomu alaykum! Bot ishga tushdi. Quyidagilardan birini tanlang:", reply_markup=get_main_menu())

# Rasm
@dp.message(F.text == "Rasm")
async def send_new_rasm(message: types.Message):
    await message.answer_photo(photo=YANGI_RASM_ID, caption="Mana, siz so'ragan rasm! 🌟", reply_markup=get_main_menu())

# Ko'rma
@dp.message(F.text == "ko'rma")
async def send_xojiakbar_photo(message: types.Message):
    await message.answer_photo(photo=XOJIAKBAR_PHOTO_ID, caption="Senga ko'rma degandim-ku 😜", reply_markup=get_main_menu())

# O'yin
@dp.message(F.text == "🎲 Tasodifiy O'yin")
async def play_random_game(message: types.Message):
    games = [DiceEmoji.DICE, DiceEmoji.DART, DiceEmoji.BASKETBALL, DiceEmoji.FOOTBALL, DiceEmoji.SLOT_MACHINE]
    await message.answer_dice(emoji=random.choice(games), reply_markup=get_main_menu())

# Ob-havo
@dp.message(F.text == "🌤 Ob-havo (Andijon)")
async def get_weather(message: types.Message):
    await message.answer("🌤 Andijon: Harorat +30°C, havo ochiq.", reply_markup=get_main_menu())

# Futbol
@dp.message(F.text == "🇺🇿 O'zbekiston O'yinlari ⚽️")
async def get_uzb_football(message: types.Message):
    await message.answer("O'yinlar soat 15:00 da boshlanadi. Sport TV orqali kuzating!", reply_markup=get_main_menu())

# Video
@dp.message(F.text == "🎥 Maxsus Video")
async def send_special_video(message: types.Message):
    await message.answer_video(video=MENING_VIDEO_ID, caption="Mana siz so'ragan video! 🎥", reply_markup=get_main_menu())

async def main():
    await dp.start_polling(bot)

if __name__ == "__main__":
    asyncio.run(main())
