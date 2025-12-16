from telegram import InlineKeyboardButton, InlineKeyboardMarkup, Update
from telegram.ext import Updater, CommandHandler, CallbackQueryHandler, CallbackContext

CHANNELS = ["@freeneetking02l1", "@freeneetdns2l2"]


def is_user_subscribed(bot, user_id):
    for channel in CHANNELS:
        try:
            member = bot.get_chat_member(chat_id=channel, user_id=user_id)
            if member.status not in ["member", "administrator", "creator"]:
                return False
        except Exception as e:
            print(e)
            return False
    return True


def main_menu():
    keyboard = [
        [InlineKeyboardButton("ℹ️ درباره ما", callback_data="about")],
        [InlineKeyboardButton("📁 دریافت فایل‌های VIP", callback_data="vip")],
        [InlineKeyboardButton("👤 آیدی سازنده ربات", callback_data="owner")],
        [InlineKeyboardButton("🎵 دانلود بهترین آهنگ‌ها", callback_data="music")]
    ]
    return InlineKeyboardMarkup(keyboard)


def start(update: Update, context: CallbackContext):
    user = update.effective_user

    keyboard = [
        [InlineKeyboardButton("✅ عضو شدم", callback_data="check")]
    ]
    reply_markup = InlineKeyboardMarkup(keyboard)

    channels_text = "\n".join([f"➤ {c}" for c in CHANNELS])

    text = (
        f"سلام {user.first_name} عزیز 👋\n\n"
        f"برای استفاده از ربات، ابتدا در کانال‌های زیر عضو شوید:\n"
        f"{channels_text}"
    )

    update.message.reply_text(text, reply_markup=reply_markup)


def button(update: Update, context: CallbackContext):
    query = update.callback_query
    user = query.from_user
    data = query.data

    query.answer()

    if data == "check":
        if is_user_subscribed(context.bot, user.id):
            query.edit_message_text(
                text=f"سلام {user.first_name} ✨\nبه ربات خوش آمدید 🌹",
                reply_markup=main_menu()
            )
        else:
            context.bot.send_message(
                chat_id=user.id,
                text="❌ هنوز عضو همه کانال‌ها نشده‌اید!\nلطفاً عضو شوید و دوباره امتحان کنید."
            )

    elif data == "about":
        query.edit_message_text(
            "🤖 این ربات برای ارائه فایل‌های خاص، VIP و محتوای ویژه ساخته شده است."
        )

    elif data == "vip":
        query.edit_message_text(
            "📥 فایل‌های VIP به‌زودی در این بخش قرار خواهند گرفت. منتظر باشید 🔥"
        )

    elif data == "owner":
        query.edit_message_text(
            "👤 سازنده ربات:\n@hedayat_4k"
        )

    elif data == "music":
        query.edit_message_text(
            "🎵 بخش موزیک به‌زودی فعال می‌شود. در حال آماده‌سازی 🎧"
        )


def main():
    TOKEN = "7973860906:AAFJZvbkyz9ZKDs20EyW2hJpDpIcc1ebUGc"

    updater = Updater(TOKEN, use_context=True)
    dp = updater.dispatcher

    dp.add_handler(CommandHandler("start", start))
    dp.add_handler(CallbackQueryHandler(button))

    print("Bot started...")
    updater.start_polling()
    updater.idle()


if __name__ == "__main__":
    main()
