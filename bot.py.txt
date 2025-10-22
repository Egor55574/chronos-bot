import os
import logging
from datetime import datetime
from telegram import Update, ReplyKeyboardMarkup
from telegram.ext import ApplicationBuilder, ContextTypes, CommandHandler, MessageHandler, filters

BOT_TOKEN = os.environ.get('BOT_TOKEN')

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

keyboard = ReplyKeyboardMarkup([["/plan", "/pomodoro"], ["/habits", "/stats"], ["/help"]], resize_keyboard=True)
user_data = {}

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user = update.effective_user
    await update.message.reply_text(
        f"🕒 Привет, {user.first_name}! Я Хронос - твой помощник по продуктивности!\n\n"
        "Выбери действие на клавиатуре ниже! 👇",
        reply_markup=keyboard
    )

async def plan(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text("🎯 Опиши свою задачу одним сообщением!")
    
async def pomodoro(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text("🍅 Pomodoro запущен! 25 минут работы начались!")
    
async def habits(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text("✅ Привычка отмечена! Молодец!")
    
async def stats(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text("📊 Статистика: сегодня 2 выполненных задачи!")
    
async def help_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text("Помощь: используй кнопки на клавиатуре!")

async def handle_message(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if update.message.text and not update.message.text.startswith('/'):
        task = update.message.text
        await update.message.reply_text(f"🎯 Отлично! Задача '{task}' принята!")

def main():
    application = ApplicationBuilder().token(BOT_TOKEN).build()
    
    application.add_handler(CommandHandler("start", start))
    application.add_handler(CommandHandler("plan", plan))
    application.add_handler(CommandHandler("pomodoro", pomodoro))
    application.add_handler(CommandHandler("habits", habits))
    application.add_handler(CommandHandler("stats", stats))
    application.add_handler(CommandHandler("help", help_command))
    application.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, handle_message))
    
    # Проверяем, находимся ли мы на Render (есть переменная PORT)
    port = int(os.environ.get('PORT', 8443))
    webhook_url = os.environ.get('WEBHOOK_URL', '')
    
    if webhook_url:
        # Используем webhook
        application.run_webhook(
            listen="0.0.0.0",
            port=port,
            url_path=BOT_TOKEN,
            webhook_url=f"{webhook_url}/{BOT_TOKEN}"
        )
    else:
        # Используем polling для локального запуска
        application.run_polling()

if __name__ == "__main__":
    main()