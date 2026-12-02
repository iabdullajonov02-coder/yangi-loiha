Bot sizning kompyuteringizda ishlaydi va Telegram serveridan yangi xabarlarni doimiy so'rab turadi. Foydalanuvchi tugma bossa, bot javob tayyorlab qaytaradi.

Foydalanuvchi yo'li:

/start bosadi va tilni tanlaydi (o'zbek yoki ingliz).
Menyudan test turini (CEFR yoki Milliy sertifikat) va fanni tanlaydi.
Savollarga A, B, C, D tugmalari bilan javob beradi. Har javobdan keyin to'g'ri javob va tushuntirish ko'rinadi.
Oxirida ball va daraja chiqadi va saqlanadi. "Natijalarim" bo'limida ko'rish mumkin.

Savollar tayyor JSON fayllarda turadi (questions/ papkasida). Bot kerakli faylni o'qiydi va variantlarni aralashtiradi. Yangi fayl qo'shsangiz, bot uni o'zi taniydi.

Natijalar bot.db bazasida saqlanadi.

Claude hozir o'chiq. API kalit qo'shilsa, savol-javob rejimi yoqiladi.

Bot ishlashi uchun python bot.py ochiq turishi kerak. Yopsangiz, bot to'xtaydi.
