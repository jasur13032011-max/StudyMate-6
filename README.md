# StudyMate-6
StudyMate Capstone loyihasining barcha uch qismini (**Django Web Service**, **React statik build**, **Telegram bot Background Worker**) bitta production **PostgreSQL** bazasiga ulab deploy qilish, ishlab chiqarish sozlamalarini to'g'irlash va yakuniy `README.md` hamda tekshiruv ro'yxatini tayyorlash tartibi quyida keltirilgan.

---

### 1. Uch qismli arxitektura va hosting xaritasi

* **PostgreSQL (Managed DB):** Django va Telegram bot uchun yagona ma'lumotlar bazasi (`DATABASE_URL` yoki `POSTGRES_*` muhit o'zgaruvchilari orqali).
* **Django Backend (Web Service — Render/Railway):** `gunicorn` bilan ishlaydi, `ALLOWED_HOSTS` va `CORS_ALLOWED_ORIGINS` (hamda `CSRF_TRUSTED_ORIGINS`) production domenlariga sozlanadi, `migrate` ishga tushiriladi.
* **React Frontend (Static Site — Vercel/Netlify):** `npm run build` orqali statik fayllar yig'iladi, `VITE_API_BASE` (yoki `REACT_APP_API_BASE`) production Django URL'ga yo'naltiriladi. Ro'yxatdan o'tish (`register`), kirish (`login`), topshiriq qo'shish va ko'rish interfeyslari ishlaydi.
* **Telegram Bot (Background Worker — Render/Railway Worker):** alohida worker jarayonida (`python telegram_bot/bot.py`) ishlaydi — HTTP port ochmaydi (`Web Service` emas), lekin Django `settings.py` va o'sha `PostgreSQL` bazasiga ulanadi.

---

### 2. Production sozlamalari (`backend` va `frontend`)

#### `backend/studymate_project/settings.py` (production uchun asosiy qismlar)

```python
import os
from urllib.parse import urlparse

SECRET_KEY = os.environ["DJANGO_SECRET_KEY"]
DEBUG = os.environ.get("DJANGO_DEBUG", "False").lower() == "true"

allowed_hosts_raw = os.environ.get("ALLOWED_HOSTS", "")
ALLOWED_HOSTS = [h.strip() for h in allowed_hosts_raw.split(",") if h.strip()]

# Agar DATABASE_URL berilsa, PostgreSQL'ni shundan olamiz; aks holda POSTGRES_* o'zgaruvchilaridan
database_url = os.environ.get("DATABASE_URL", "").strip()
if database_url:
    parsed = urlparse(database_url)
    DATABASES = {
        "default": {
            "ENGINE": "django.db.backends.postgresql",
            "NAME": parsed.path.lstrip("/"),
            "USER": parsed.username or "",
            "PASSWORD": parsed.password or "",
            "HOST": parsed.hostname or "",
            "PORT": str(parsed.port or 5432),
            "CONN_MAX_AGE": 60,
        }
    }
else:
    DATABASES = {
        "default": {
            "ENGINE": "django.db.backends.postgresql",
            "NAME": os.environ["POSTGRES_DB"],
            "USER": os.environ["POSTGRES_USER"],
            "PASSWORD": os.environ["POSTGRES_PASSWORD"],
            "HOST": os.environ.get("POSTGRES_HOST", "localhost"),
            "PORT": os.environ.get("POSTGRES_PORT", "5432"),
            "CONN_MAX_AGE": 60,
        }
    }

cors_origins_raw = os.environ.get("CORS_ALLOWED_ORIGINS", "")
CORS_ALLOWED_ORIGINS = [o.strip() for o in cors_origins_raw.split(",") if o.strip()]
CORS_ALLOW_HEADERS = [
    "authorization",
    "content-type",
]

```

#### Backend start buyrug'i (Web Service)

Migratsiya va serverni bitta start/build oqimida bajaring (masalan, Build Command: `pip install -r requirements.txt && python manage.py migrate`, Start Command: `gunicorn studymate_project.wsgi:application --bind 0.0.0.0:$PORT`).

#### Background Worker ishga tushirish buyrug'i (Telegram Bot)

* Turi: **Background Worker** (HTTP Web Service emas).
* Start Command: `python telegram_bot/bot.py`
* Muhit o'zgaruvchilari: `TELEGRAM_BOT_TOKEN`, `DJANGO_SETTINGS_MODULE=studymate_project.settings`, `DJANGO_SECRET_KEY`, `ALLOWED_HOSTS`, `DATABASE_URL` (yoki `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_HOST`, `POSTGRES_PORT`) — **Django Web Service bilan aynan bir xil baza**.

#### Frontend API bazasi (`frontend/src/api/client.js`)

```javascript
const API_BASE = (
  import.meta.env?.VITE_API_BASE ||
  process.env?.REACT_APP_API_BASE ||
  "http://localhost:8000"
).replace(/\/+$/, "");

```

Vercel/Netlify sozlamalarida `VITE_API_BASE` (yoki `REACT_APP_API_BASE`) qiymatini `https://<django-backend-domeni>` qilib ko'rsating.

---

### 3. Yakuniy sinov ro'yxati (deploy'dan keyin tekshirish)

1. **Bitta PostgreSQL baza:** Django Web Service va Telegram Bot Worker'dagi `DATABASE_URL` / `POSTGRES_*` qiymatlari bir xil ekanligini tekshiring.
2. **Migratsiyalar:** Deploy logida `python manage.py migrate` xatosiz o'tganini va `Token`, `Topshiriq`, `Profile` jadvallari yaratilganini tekshiring.
3. **Web saytda oqimlar:**
* Yangi foydalanuvchi **ro'yxatdan o'tadi** (`POST /api/register/`).
* **Kirish** (`POST /api/login/`) ishlaydi va token `localStorage`'da saqlanadi.
* **Topshiriq qo'shish** (`POST /api/topshiriqlar/`) va **ko'rish** (`GET /api/topshiriqlar/`) faqat shu foydalanuvchi uchun ishlaydi.


4. **Telegram bot (Background Worker):**
* Worker logida `Application` ishga tushgani ko'rinadi (`Web Service` sifatida port kutib turmaydi).
* Web saytdan olingan kod bilan `/link KOD` yuborilganda bazadagi `Profile.telegram_chat_id` to'ldiriladi va `link_kodi` `None` bo'ladi.
* `/topshiriqlar` yuborilganda web saytda qo'shilgan bajarilmagan topshiriqlar botda chiqadi.


5. **Repository tayyorligi:** Backend, frontend va bot kodlari hamda yangilangan `README.md` GitHub repo'ga push qilinganini tekshiring (`live_demo_url` alohida shart bo'lmasa ham, `README.md` ichida jonli havolalar va sinov ro'yxatini keltiring).

---

### 4. `README.md` namunasi (jonli havolalar va sinov ro'yxati bilan)

```markdown
# StudyMate — Capstone Yakuniy Loyiha

StudyMate — talabalar topshiriqlarini boshqarish tizimi. Loyiha **Django** (Web Service), **React** (Static Build) va **Telegram Bot** (Background Worker) qismlaridan iborat bo'lib, barchasi bitta **PostgreSQL** bazasiga ulangan.

## Jonli havolalar (Live Deployment)

- **Frontend (React Static Build):** `https://YOUR-FRONTEND-URL.vercel.app`
- **Backend API (Django Web Service):** `https://YOUR-BACKEND-URL.onrender.com`
- **Telegram Bot:** `@YOUR_BOT_USERNAME` (Background Worker sifatida ishlaydi)
- **Ma'lumotlar bazasi:** Managed PostgreSQL (Backend va Bot yagona bazaga ulangan)

## Arxitektura

- `backend/` — Django REST/JSON API (`register`, `login`, `topshiriqlar`, `Token`, `Topshiriq`, `Profile` modellari, `token_talab_qilish` dekoratori, `send_reminders` management command).
- `frontend/` — React ilova (`localStorage` token saqlash, ro'yxatdan o'tish, kirish, topshiriq qo'shish va ko'rish).
- `telegram_bot/bot.py` — `django.setup()` orqali Django ORM'ga ulangan Background Worker (`/start`, `/link KOD`, `/topshiriqlar`).

## Yakuniy sinov ro'yxati (Final Verification Checklist)\
50/100 natija o'qituvchi fikrida aniq ko'rsatilgan sabab bilan bog'liq: `README.md` mazmuni yaxshi bo'lsa-da, repozitoriyga hali **haqiqiy kod fayllari va migratsiyalar** commit qilinmagan (faqat `README.md` va 2 ta commit bor). Kamida **75/100** ball olish uchun AI va o'qituvchi tekshiruvi repozitoriy ichida ishlaydigan kodni ko'rishi kerak.

---

### Nima uchun 50/100 bo'ldi va nimani to'g'irlash kerak?

1. **Faqat `README.md` borligi:** Tekshiruv tizimi `backend/`, `frontend/` va `telegram_bot/` papkalaridagi fayllarni (`models.py`, `views.py`, `decorators.py`, migratsiyalar, React manba/build sozlamalari, `bot.py`) qidiradi. Hujjatning o'zi kod o'rnini bosmaydi.
2. **Kam commitlar (2 ta):** Butun loyihani bitta-ikkita katta urinishda emas, har bir modul bo'yicha alohida commitlarga ajratish tarixni o'qishni osonlashtiradi.
3. **Uchala qismning bir xil PostgreSQL'ga ulanishi:** Web Service (Django) va Background Worker (Telegram bot) bitta `DATABASE_URL` / `POSTGRES_*` konfiguratsiyasiga tayanishi kerak.

---

### 75+ ballga chiqish uchun 4 kunlik amaliy reja

* **1-kun — Backend va migratsiyalar (`backend/`):**
* `Token`, `Topshiriq` va `Profile` modellarini yakunlang, `makemigrations` orqali migratsiya fayllarini yarating va repo'ga qo'shing (`.gitignore` migratsiyalarni bloklamasin).
* `register`, `login`, `topshiriqlar` endpointlari, `token_talab_qilish` dekoratori (`Token.DoesNotExist` -> `401`) va `send_reminders` komandasini alohida fayllarga ajrating.
* Production `settings.py` da `ALLOWED_HOSTS`, `CORS_ALLOWED_ORIGINS` va `DATABASE_URL` / `POSTGRES_*` ulanishini sozlang.


* **2-kun — Telegram bot Background Worker (`telegram_bot/`):**
* `telegram_bot/bot.py` ichida `django.setup()` ni model importlaridan oldin chaqiring.
* `/link KOD` (`telegram_chat_id` yozish, `link_kodi` ni `None` qilish) va `/topshiriqlar` (bog'lanmagan holatda tushunarli xabar, bog'langan holatda bajarilmagan topshiriqlar) oqimlarini sinang.


* **3-kun — React Frontend (`frontend/`):**
* Ro'yxatdan o'tish, kirish (`localStorage` token + `Authorization` header) va topshiriq qo'shish/ko'rish oynalarini tayyorlang.
* Production API manzilini muhit o'zgaruvchisi orqali oling va `npm run build` muvaffaqiyatli o'tishini tekshiring.


* **4-kun — Deploy, kichik commitlar va yakuniy tekshiruv:**
* Hostingda PostgreSQL, Web Service (Django), Static Site (React) va Background Worker (Bot) ni ishga tushiring.
* O'zgarishlarni bosqichma-bosqich commit qilib `push` bajaring va jonli muhitda barcha talablarni qayta sinovdan o'tkazing.



---

### Git'ga push qilishdan oldingi tezkor tekshiruv

```bash
git status
git log --oneline -n 5

```

`git status` natijasida `README.md` dan tashqari `backend/`, `frontend/` va `telegram_bot/` fayllari ham kuzatilayotganiga (tracked) ishonch hosil qiling.

Qaysi qismni (`backend` migratsiya/sozlamalari, `telegram_bot/bot.py` yoki `frontend` build/so'rovlar) birinchi bo'lib repozitoriyga joylashtirishni rejalashtiryapsiz?

- [ ] Django backend haqiqiy hostingda **Web Service** sifatida ishlayapti va migratsiyalar qo'llangan.
- [ ] React frontend haqiqiy hostingda **statik build** sifatida deploy qilingan va `VITE_API_BASE` / `REACT_APP_API_BASE` to'g'ri sozlangan.
- [ ] Telegram bot haqiqiy hostingda **Background Worker** sifatida ishlayapti.
- [ ] Django backend va Telegram bot **bir xil production PostgreSQL** bazasiga ulangan.
- [ ] Web saytda **ro'yxatdan o'tish**, **kirish** va **topshiriq qo'shish** ishlaydi.
- [ ] Botda `/link KOD` hisobni bog'laydi (`telegram_chat_id` yoziladi, `link_kodi` tozalanadi) va `/topshiriqlar` bajarilmagan topshiriqlarni qaytaradi.
- [ ] Bog'lanmagan foydalanuvchi botga `/topshiriqlar` yuborganda tushunarli xabar oladi.
- [ ] `send_reminders` komandasi (qo'lda yoki `cron` orqali) 24 soat ichidagi bajarilmagan topshiriqlar uchun eslatma yuboradi.

```
