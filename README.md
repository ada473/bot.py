# bot.py
import telebot  # 🔑 المفتاح السحري من BotFather TOKEN = "حط_التوكن_متاعك_هنا"  bot = telebot.TeleBot(TOKEN)  # أمر /start @bot.message_handler(commands=['start']) def start(message):     bot.reply_to(message, "👋 مرحبا! أنا صديقك البوت 🤖")  # أمر /help @bot.message_handler(commands=['help']) def
