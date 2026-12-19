from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import Application, CommandHandler, CallbackQueryHandler, MessageHandler, filters, ContextTypes

TOKEN = "9143477130:AAHDp3bmCRkxmU9E4cZ9-tS21BzenBG_qjQ"
SHAM_ID = "971fc20647094af3c4fcf1049776088c"

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    keyboard = [
        [InlineKeyboardButton("💳 شحن الرصيد - شام كاش", callback_data="charge")],
        [InlineKeyboardButton("انشاء حساب", callback_data="create")],
        [InlineKeyboardButton("سحب الحساب", callback_data="withdraw")],
        [InlineKeyboardButton("سحب من البوت", callback_data="withdraw_bot")],
        [InlineKeyboardButton("قناة ايفون والاموال", url="https://t.me/Aliblbe")],
    ]
    await update.message.reply_text("اهلا فيك بوكيل الشحن الادلبي، اختار:", reply_markup=InlineKeyboardMarkup(keyboard))

async def button(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()
    data = query.data
    if data == "charge":
        try:
            with open("shamcash.jpg", "rb") as photo:
                await query.message.reply_photo(photo, caption=f"حول على شام كاش\nالاسم: soriy\nالمعرف: {SHAM_ID}\nبعد التحويل ابعت صورة التحويل هون: @Aliblbe")
        except:
            await query.edit_message_text(f"حول على شام كاش\nالاسم: soriy\nالمعرف: {SHAM_ID}\nبعد التحويل ابعت صورة التحويل: @Aliblbe")
    elif data == "create":
        await query.edit_message_text("ابعت رقمك، وسيتم انشاء حسابك والتواصل معك: @Aliblbe")
    elif data == "withdraw":
        await query.edit_message_text("ابعت رقم حسابك والمبلغ المراد سحبه: @Aliblbe")
    elif data == "withdraw_bot":
        await query.edit_message_text("ابعت المبلغ المراد سحبه من البوت: @Aliblbe")

async def message(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text("تم استلام رسالتك، سيتم التواصل معك بشكل مباشر من قبل الادارة: @Aliblbe")

def main():
    app = Application.builder().token(TOKEN).build()
    app.add_handler(CommandHandler("start", start))
    app.add_handler(CallbackQueryHandler(button))
    app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, message))
    app.run_polling()

if __name__ == "__main__":
    main()
