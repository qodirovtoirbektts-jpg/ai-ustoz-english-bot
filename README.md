# 🎓 AI Ustoz English — Shaxsiy Ingliz Tili Repetitor Telegram Boti

Ushbu bot sunʼiy intellekt (Google Gemini AI), nutq sintezi (TTS) va interaktiv metodika yordamida oʻzbek tilida soʻzlashuvchi oʻquvchilarga ingliz tilini oson va qiziqarli oʻrgatuvchi toʻliq tizimdir.

---

## 🌟 Asosiy Imkoniyatlar

1. 🗣️ **Jonli Suhbat (Speaking Practice):**
   - Istalgan mavzuda matn yoki **ovozli xabar (voice note)** yuborish.
   - Har bir xabarga sunʼiy intellekt tahlili: grammatik xatolarni oʻzbekcha tushuntirib toʻgʻirlash.
   - Bot har bir javobni tabiiy inglizcha aksentda **ovozli (voice)** shaklda qaytaradi.

2. ✍️ **Grammatika Tekshirish (Grammar Checker):**
   - Har qanday inglizcha gap yoki inshoni chuqur tekshirish.
   - Xatoni koʻrsatish (❌ Xato ➔ ✅ Toʻgʻrisi) va oʻzbek tilida qoidasini batafsil izohlash.
   - Gapni yanada tabiiy (Native speaker) darajasiga chiqarish boʻyicha tavsiyalar.

3. 🎯 **IELTS Mock Speaking Simulyatori:**
   - Real imtihon muhiti: **Part 1**, **Part 2 (Cue card)**, **Part 3**.
   - Ovozli yoki matnli javob berish.
   - 4 ta mezon boʻyicha baholash: Fluency, Lexical Resource, Grammar, Pronunciation va **Band Score** (5.5 - 9.0).

4. 📚 **Kun Soʻzi va Shaxsiy Lugʻat (Word of the Day & Vocabulary):**
   - Foydalanuvchi darajasiga mos yuqori darajadagi yangi soʻzlar.
   - IPA transkripsiya, oʻzbekcha tarjima, inglizcha taʼrif, kontekstli misollar va kollokatsiyalar.
   - Tugma orqali soʻzni toʻgʻri talaffuzini eshitish va shaxsiy lugʻatga saqlab qoʻyish (`/mywords`).

5. 🧩 **Interaktiv Testlar (Daily Quiz):**
   - 4 variantli (A, B, C, D) grammatika va lugʻat testlari.
   - Toʻgʻri/notoʻgʻri javob berganda darhol oʻzbekcha qoidaning tushuntirilishi.
   - Ballar (gamification) tizimi.

6. ⚙️ **Foydalanuvchi Sozlamalari:**
   - CEFR darajasini belgilash: `A1`, `A2`, `B1`, `B2`, `C1`, `IELTS`.
   - Ovozli javobni yoqish / oʻchirish.
   - Aksent va ovozni tanlash: AQSh (Aria, Guy), Buyuk Britaniya (Sonia, Ryan).
   - Faollik seriyasi (Daily Streak) va ballar hisobi.

---

## 📁 Loyiha Strukturasi

```text
├── bot/
│   ├── database/          # SQLite + SQLAlchemy async modellar va sessiyalar
│   │   ├── models.py      # User, Vocabulary, ConversationMessage, QuizResult
│   │   └── session.py     # Database engine va init_db
│   ├── handlers/          # Aiogram 3.x routerlari
│   │   ├── start.py       # /start va /help buyruqlari
│   │   ├── conversation.py# Jonli suhbat va matnni qayta ishlash
│   │   ├── voice.py       # Audio va ovozli xabarlarni tahlil qilish
│   │   ├── grammar.py     # /grammar va /check buyruqlari
│   │   ├── ielts.py       # /ielts Mock Speaking simulyatori
│   │   ├── vocab.py       # /vocab va /mywords lugʻat tizimi
│   │   ├── quiz.py        # /quiz test savollari
│   │   └── settings_h.py  # /settings daraja va ovoz sozlamalari
│   ├── keyboards/         # Reply va Inline tugmalar
│   ├── services/          # Gemini AI, TTS (audio sintez) va User servislar
│   ├── utils/             # Tizim promptlari (AI koʻrsatmalari)
│   ├── config.py          # Sozlamalar (.env yuklash)
│   └── main.py            # Botni ishga tushiruvchi asosiy modul
├── tests/                 # Pytest testlar toʻplami (DB, TTS, Gemini)
├── run.py                 # Render / Cloud serverlar uchun health-server bilan ishga tushirish
├── pytest.ini             # Test konfiguratsiyasi
├── requirements.txt       # Kerakli kutubxonalar roʻyxati
└── .env                   # Bot token va API kalitlar
```

---

## 🚀 Ishga Tushirish

### 1. Mahalliy (Kompyuteringizda) ishga tushirish:

Terminalda virtual muhit orqali quyidagi buyruqni bering:
```bash
python run.py
```
yoki:
```bash
python -m bot.main
```

### 2. Testlarni tekshirish:
```bash
pytest
```

---

## ☁️ 24/7 Bepul Serverga Yuklash (Render.com)

1. Loyihani GitHub repozitoriyangizga yuklang (`git push`).
2. [Render.com](https://render.com) da **New Web Service** yoki **New Background Worker** yarating.
3. Repozitoriyangizni ulang.
4. Quyidagi parametrlarni kiriting:
   - **Environment:** `Python`
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `python run.py`
5. **Environment Variables** boʻlimida:
   - `BOT_TOKEN` = Sizning Telegram Bot Tokeningiz
   - `GEMINI_API_KEY` = Sizning Google Gemini API kalitingiz
   - `PORT` = `8080` (Web Service tanlasangiz)

Shunda botingiz 24/7 rejimda toʻxtovsiz ishlaydi!
