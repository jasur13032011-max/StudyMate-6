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
Repozitoriyga kod va migratsiya fayllarini qo'shish hamda commit tarixini boyitish uchun har bir qismni alohida fayllarga ajratib, bosqichma-bosqich commit qilish eng ishonchli yo'l. Quyida avvalgi suhbatlarda muhokama qilingan StudyMate loyihasining **React frontend fayllari (`client.js`, `LoginForm.jsx`, `RegisterForm.jsx`, `App.jsx`)** hamda **migratsiyalar va commitlarni ko'paytirish tartibi** keltirilgan.

---

### 1. Frontend fayllari (`frontend/src/`)

#### `frontend/src/api/client.js`

```javascript
const API_BASE = (
  import.meta.env?.VITE_API_BASE ||
  process.env?.REACT_APP_API_BASE ||
  "http://localhost:8000"
).replace(/\/+$/, "");

const TOKEN_KEY = "studymate_token";

export function getToken() {
  return localStorage.getItem(TOKEN_KEY);
}

export function setToken(token) {
  localStorage.setItem(TOKEN_KEY, token);
}

export function clearToken() {
  localStorage.removeItem(TOKEN_KEY);
}

export async function parseJsonSafe(response) {
  try {
    return await response.json();
  } catch {
    return null;
  }
}

export async function authFetch(endpoint, options = {}) {
  const token = getToken();
  const headers = {
    "Content-Type": "application/json",
    ...(options.headers || {}),
  };

  if (token) {
    headers["Authorization"] = `Token ${token}`;
  }

  const response = await fetch(`${API_BASE}${endpoint}`, {
    ...options,
    headers,
  });

  if (response.status === 401) {
    clearToken();
  }

  return response;
}

```

#### `frontend/src/components/LoginForm.jsx`

```jsx
import { useState } from "react";
import { parseJsonSafe, setToken } from "../api/client";

const API_BASE = (
  import.meta.env?.VITE_API_BASE ||
  process.env?.REACT_APP_API_BASE ||
  "http://localhost:8000"
).replace(/\/+$/, "");

export default function LoginForm({ onLoginSuccess, onSwitchToRegister }) {
  const [username, setUsername] = useState("");
  const [password, setPassword] = useState("");
  const [error, setError] = useState("");
  const [loading, setLoading] = useState(false);

  async function handleSubmit(e) {
    e.preventDefault();
    setError("");
    setLoading(true);

    try {
      const res = await fetch(`${API_BASE}/api/login/`, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ username, password }),
      });

      const data = await parseJsonSafe(res);

      if (!res.ok) {
        setError(data?.detail || "Kirishda xatolik yuz berdi.");
        return;
      }

      if (!data?.token) {
        setError("Serverdan token qaytmadi.");
        return;
      }

      setToken(data.token);
      onLoginSuccess?.(data);
    } catch {
      setError("Server bilan bog'lanib bo'lmadi.");
    } finally {
      setLoading(false);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <h2>StudyMate — Kirish</h2>
      {error && <p style={{ color: "crimson" }}>{error}</p>}

      <div>
        <label htmlFor="login-username">Foydalanuvchi nomi</label>
        <input
          id="login-username"
          type="text"
          value={username}
          onChange={(e) => setUsername(e.target.value)}
          required
        />
      </div>

      <div>
        <label htmlFor="login-password">Parol</label>
        <input
          id="login-password"
          type="password"
          value={password}
          onChange={(e) => setPassword(e.target.value)}
          required
        />
      </div>

      <button type="submit" disabled={loading}>
        {loading ? "Kirilmoqda..." : "Kirish"}
      </button>

      {onSwitchToRegister && (
        <p>
          Akkauntingiz yo'qmi?{" "}
          <button type="button" onClick={onSwitchToRegister}>
            Ro'yxatdan o'tish
          </button>
        </p>
      )}
    </form>
  );
}

```

#### `frontend/src/components/RegisterForm.jsx`

```jsx
import { useState } from "react";
import { parseJsonSafe, setToken } from "../api/client";

const API_BASE = (
  import.meta.env?.VITE_API_BASE ||
  process.env?.REACT_APP_API_BASE ||
  "http://localhost:8000"
).replace(/\/+$/, "");

export default function RegisterForm({ onRegisterSuccess, onSwitchToLogin }) {
  const [username, setUsername] = useState("");
  const [password, setPassword] = useState("");
  const [error, setError] = useState("");
  const [loading, setLoading] = useState(false);

  async function handleSubmit(e) {
    e.preventDefault();
    setError("");
    setLoading(true);

    try {
      const res = await fetch(`${API_BASE}/api/register/`, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ username, password }),
      });

      const data = await parseJsonSafe(res);

      if (!res.ok) {
        setError(data?.detail || "Ro'yxatdan o'tishda xatolik yuz berdi.");
        return;
      }

      if (data?.token) {
        setToken(data.token);
      }

      onRegisterSuccess?.(data);
    } catch {
      setError("Server bilan bog'lanib bo'lmadi.");
    } finally {
      setLoading(false);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <h2>StudyMate — Ro'yxatdan o'tish</h2>
      {error && <p style={{ color: "crimson" }}>{error}</p>}

      <div>
        <label htmlFor="reg-username">Foydalanuvchi nomi</label>
        <input
          id="reg-username"
          type="text"
          value={username}
          onChange={(e) => setUsername(e.target.value)}
          required
        />
      </div>

      <div>
        <label htmlFor="reg-password">Parol (kamida 6 belgi)</label>
        <input
          id="reg-password"
          type="password"
          value={password}
          onChange={(e) => setPassword(e.target.value)}
          minLength={6}
          required
        />
      </div>

      <button type="submit" disabled={loading}>
        {loading ? "Yaratilmoqda..." : "Ro'yxatdan o'tish"}
      </button>

      {onSwitchToLogin && (
        <p>
          Akkauntingiz bormi?{" "}
          <button type="button" onClick={onSwitchToLogin}>
            Kirish
          </button>
        </p>
      )}
    </form>
  );
}

```

#### `frontend/src/App.jsx`

```jsx
import { useCallback, useEffect, useState } from "react";
import { authFetch, clearToken, getToken, parseJsonSafe } from "./api/client";
import LoginForm from "./components/LoginForm";
import RegisterForm from "./components/RegisterForm";

export default function App() {
  const [isAuthenticated, setIsAuthenticated] = useState(() => Boolean(getToken()));
  const [authMode, setAuthMode] = useState("login");
  const [topshiriqlar, setTopshiriqlar] = useState([]);
  const [sarlavha, setSarlavha] = useState("");
  const [linkKodi, setLinkKodi] = useState("");
  const [loading, setLoading] = useState(false);
  const [submitting, setSubmitting] = useState(false);
  const [error, setError] = useState("");

  const fetchTopshiriqlar = useCallback(async (signal) => {
    setLoading(true);
    setError("");

    try {
      const res = await authFetch("/api/topshiriqlar/", { signal });

      if (res.status === 401) {
        setIsAuthenticated(false);
        setTopshiriqlar([]);
        return;
      }

      const data = await parseJsonSafe(res);
      if (!res.ok) {
        setError(data?.detail || `Xatolik yuz berdi (kod: ${res.status}).`);
        return;
      }

      setTopshiriqlar(Array.isArray(data?.topshiriqlar) ? data.topshiriqlar : []);
    } catch (err) {
      if (err.name !== "AbortError") {
        setError("Server bilan bog'lanishda xatolik yuz berdi.");
      }
    } finally {
      if (!signal?.aborted) {
        setLoading(false);
      }
    }
  }, []);

  useEffect(() => {
    if (!isAuthenticated) return;

    const controller = new AbortController();
    fetchTopshiriqlar(controller.signal);
    return () => controller.abort();
  }, [isAuthenticated, fetchTopshiriqlar]);

  async function handleAddTask(e) {
    e.preventDefault();
    const trimmed = sarlavha.trim();
    if (!trimmed) return;

    setSubmitting(true);
    setError("");

    try {
      const res = await authFetch("/api/topshiriqlar/", {
        method: "POST",
        body: JSON.stringify({ sarlavha: trimmed }),
      });

      if (res.status === 401) {
        setIsAuthenticated(false);
        setTopshiriqlar([]);
        return;
      }

      const data = await parseJsonSafe(res);
      if (!res.ok) {
        setError(data?.detail || "Topshiriq qo'shishda xatolik.");
        return;
      }

      setSarlavha("");
      if (data?.id) {
        setTopshiriqlar((prev) => [data, ...prev]);
      } else {
        await fetchTopshiriqlar();
      }
    } catch {
      setError("Topshiriq yuborishda xatolik yuz berdi.");
    } finally {
      setSubmitting(false);
    }
  }

  async function handleGenerateLinkCode() {
    setError("");
    try {
      const res = await authFetch("/api/telegram/link-code/", { method: "POST" });
      if (res.status === 401) {
        setIsAuthenticated(false);
        return;
      }
      const data = await parseJsonSafe(res);
      if (!res.ok) {
        setError(data?.detail || "Kod yaratib bo'lmadi.");
        return;
      }
      setLinkKodi(data?.link_kodi || "");
    } catch {
      setError("Telegram bog'lash kodini olishda xatolik.");
    }
  }

  function handleLogout() {
    clearToken();
    setIsAuthenticated(false);
    setTopshiriqlar([]);
    setLinkKodi("");
    setError("");
  }

  if (!isAuthenticated) {
    if (authMode === "register") {
      return (
        <RegisterForm
          onRegisterSuccess={() => {
            setError("");
            setIsAuthenticated(Boolean(getToken()));
          }}
          onSwitchToLogin={() => {
            setError("");
            setAuthMode("login");
          }}
        />
      );
    }

    return (
      <LoginForm
        onLoginSuccess={() => {
          setError("");
          setIsAuthenticated(true);
        }}
        onSwitchToRegister={() => {
          setError("");
          setAuthMode("register");
        }}
      />
    );
  }

  return (
    <div>
      <header>
        <h1>StudyMate — Topshiriqlar</h1>
        <button type="button" onClick={handleGenerateLinkCode}>
          Telegram bog'lash kodi
        </button>
        <button type="button" onClick={handleLogout}>
          Chiqish
        </button>
      </header>

      {linkKodi && (
        <p>
          Botga yuboring: <code>/link {linkKodi}</code>
        </p>
      )}

      <form onSubmit={handleAddTask}>
        <input
          type="text"
          placeholder="Yangi topshiriq sarlavhasi..."
          value={sarlavha}
          onChange={(e) => setSarlavha(e.target.value)}
          required
        />
        <button type="submit" disabled={submitting}>
          {submitting ? "Qo'shilmoqda..." : "Qo'shish"}
        </button>
      </form>

      {loading && <p>Yuklanmoqda...</p>}
      {error && <p style={{ color: "crimson" }}>{error}</p>}

      {!loading && !error && topshiriqlar.length === 0 && (
        <p>Hozircha topshiriqlar yo'q.</p>
      )}

      <ul>
        {topshiriqlar.map((item) => (
          <li key={item.id}>
            {item.sarlavha} {item.bajarildi ? "✓" : ""}
          </li>
        ))}
      </ul>
    </div>
  );
}
Yana bir bor xuddi shu sabab qayd etilgan: `README.md` mazmuni, arxitektura tavsifi, muhit o'zgaruvchilari va start buyruqlari yaxshi bo'lsa-da, GitHub repozitoriyning o'zida hali **`backend/`, `frontend/` va `telegram_bot/` kod fayllari hamda migratsiyalar** yo'q va commitlar faqat 2 ta.

Tekshiruvda faqat `README.md` emas, repozitoriy ichidagi **haqiqiy fayllar va commit tarixi** baholanadi. Quyida buni tez va tartibli hal qilish uchun aniq harakat ketma-ketligi berilgan.

---

### 1. Repozitoriy ichida bo'lishi shart bo'lgan fayllar

Loyiha ildizida `README.md` bilan bir qatorda quyidagi papka va fayllar haqiqiy kod bilan turishi kerak:

* **Backend (`backend/`):**
* `backend/manage.py`, `backend/requirements.txt`
* `backend/studymate_project/settings.py`, `urls.py`, `wsgi.py`
* `backend/tasks/models.py` (`Token`, `Topshiriq`, `Profile`)
* `backend/tasks/decorators.py` (`token_talab_qilish`)
* `backend/tasks/views.py`, `backend/tasks/urls.py`, `backend/tasks/tests.py`
* `backend/tasks/management/commands/send_reminders.py`
* `backend/tasks/migrations/0001_initial.py` (va keyingi migratsiyalar)


* **Frontend (`frontend/`):**
* `frontend/package.json`
* `frontend/src/api/client.js`, `frontend/src/App.jsx`
* `frontend/src/components/LoginForm.jsx`, `frontend/src/components/RegisterForm.jsx`


* **Telegram Bot (`telegram_bot/`):**
* `telegram_bot/bot.py` (`django.setup()` model importlaridan oldin chaqirilgan)



---

### 2. Migratsiyalarni yaratish va `.gitignore` tekshiruvi

1. `backend/tasks/models.py` tayyor bo'lgach, migratsiya yarating:
```bash
cd backend
python manage.py makemigrations
cd ..

```


2. `backend/tasks/migrations/0001_initial.py` fayli yaratilganiga ishonch hosil qiling.
3. `.gitignore` faylida `migrations/`, `*.jsx`, `*.js` yoki `bot.py` tasodifan yopib qo'yilmaganini tekshiring (faqat `.venv/`, `__pycache__/`, `node_modules/`, `dist/`, `.env`, `*.sqlite3` istisno qilinsin).

---

### 3. Commitlarni modul bo'yicha alohida ajratib push qilish

Barcha fayllarni bitta urinishda emas, har bir modul bo'yicha alohida commit qiling:

```bash
git add backend/tasks/models.py backend/tasks/migrations/
git commit -m "feat(models): add Token, Topshiriq, and Profile models and migrations"

git add backend/tasks/decorators.py backend/tasks/views.py backend/tasks/urls.py
git commit -m "feat(api): add auth endpoints, token decorator, and user-scoped tasks"
Sabab o'zgarmadi: `README.md` mazmuni yaxshi baholangan, lekin GitHub repozitoriyning o'zida hali **`backend/`, `frontend/` va `telegram_bot/` kod fayllari hamda migratsiyalar** yo'q va commitlar faqat 2 ta.

Avvalgi javoblarda kodlarning ko'pi keltirilgan bo'lsa-da, **Django loyihasining asosiy `settings.py`, `urls.py`, `wsgi.py`, `manage.py` hamda `frontend/package.json` va `render.yaml**` fayllari hali to'liq berilmagan edi. Quyida aynan shu yetishmayotgan fayllar va repozitoriyga push qilishning eng aniq tekshiruv bosqichlari keltirilgan.

---

### 1. Yetishmayotgan asosiy konfiguratsiya fayllari

#### `backend/manage.py`

```python
#!/usr/bin/env python
import os
import sys


def main():
    os.environ.setdefault("DJANGO_SETTINGS_MODULE", "studymate_project.settings")
    try:
        from django.core.management import execute_from_command_line
    except ImportError as exc:
        raise ImportError(
            "Django o'rnatilmagan yoki virtual muhit faollashtirilmagan."
        ) from exc
    execute_from_command_line(sys.argv)


if __name__ == "__main__":
    main()

```

#### `backend/studymate_project/settings.py`

```python
import os
from pathlib import Path
from urllib.parse import urlparse

BASE_DIR = Path(__file__).resolve().parent.parent

SECRET_KEY = os.environ.get("DJANGO_SECRET_KEY", "dev-insecure-secret-key-change-in-prod")
DEBUG = os.environ.get("DJANGO_DEBUG", "False").lower() == "true"

allowed_hosts_raw = os.environ.get("ALLOWED_HOSTS", "localhost,127.0.0.1")
ALLOWED_HOSTS = [h.strip() for h in allowed_hosts_raw.split(",") if h.strip()]

INSTALLED_APPS = [
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",
    "corsheaders",
    "tasks",
]

MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "corsheaders.middleware.CorsMiddleware",
    "django.contrib.sessions.middleware.SessionMiddleware",
    "django.middleware.common.CommonMiddleware",
    "django.middleware.csrf.CsrfViewMiddleware",
    "django.contrib.auth.middleware.AuthenticationMiddleware",
    "django.contrib.messages.middleware.MessageMiddleware",
    "django.middleware.clickjacking.XFrameOptionsMiddleware",
]

ROOT_URLCONF = "studymate_project.urls"

TEMPLATES = [
    {
        "BACKEND": "django.template.backends.django.DjangoTemplates",
        "DIRS": [],
        "APP_DIRS": True,
        "OPTIONS": {
            "context_processors": [
                "django.template.context_processors.request",
                "django.contrib.auth.context_processors.auth",
                "django.contrib.messages.context_processors.messages",
            ],
        },
    },
]

WSGI_APPLICATION = "studymate_project.wsgi.application"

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
            "NAME": os.environ.get("POSTGRES_DB", "studymate_db"),
            "USER": os.environ.get("POSTGRES_USER", "studymate_user"),
            "PASSWORD": os.environ.get("POSTGRES_PASSWORD", ""),
            "HOST": os.environ.get("POSTGRES_HOST", "localhost"),
            "PORT": os.environ.get("POSTGRES_PORT", "5432"),
            "CONN_MAX_AGE": 60,
        }
    }

AUTH_PASSWORD_VALIDATORS = [
    {"NAME": "django.contrib.auth.password_validation.UserAttributeSimilarityValidator"},
    {"NAME": "django.contrib.auth.password_validation.MinimumLengthValidator"},
    {"NAME": "django.contrib.auth.password_validation.CommonPasswordValidator"},
    {"NAME": "django.contrib.auth.password_validation.NumericPasswordValidator"},
]

LANGUAGE_CODE = "uz"
TIME_ZONE = "Asia/Tashkent"
USE_I18N = True
USE_TZ = True
STATIC_URL = "static/"
DEFAULT_AUTO_FIELD = "django.db.models.BigAutoField"

cors_origins_raw = os.environ.get("CORS_ALLOWED_ORIGINS", "http://localhost:5173,http://localhost:3000")
CORS_ALLOWED_ORIGINS = [o.strip() for o in cors_origins_raw.split(",") if o.strip()]
CORS_ALLOW_HEADERS = [
    "authorization",
    "content-type",
]

```

#### `backend/studymate_project/urls.py` va `backend/studymate_project/wsgi.py`

```python
# backend/studymate_project/urls.py
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path("admin/", admin.site.urls),
    path("", include("tasks.urls")),
]

```

```python
# backend/studymate_project/wsgi.py
import os
from django.core.wsgi import get_wsgi_application

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "studymate_project.settings")
application = get_wsgi_application()

```

#### `frontend/package.json` (Vite misolida)

```json
{
  "name": "studymate-frontend",
  "private": true,
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.3.1",
    "react-dom": "^18.3.1"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.3.0",
    "vite": "^5.4.0"
  }
}

```

#### `render.yaml` (Web Service + Background Worker + PostgreSQL uchun Blueprint)

```yaml
databases:
  - name: studymate-db
    databaseName: studymate_db
    user: studymate_user

services:
  - type: web
    name: studymate-backend
    runtime: python
    rootDir: backend
    buildCommand: pip install -r requirements.txt && python manage.py migrate
    startCommand: gunicorn studymate_project.wsgi:application --bind 0.0.0.0:$PORT
    envVars:
      - key: DJANGO_SECRET_KEY
        generateValue: true
      - key: DJANGO_DEBUG
        value: "False"
      - key: ALLOWED_HOSTS
        value: "*"
      - key: DATABASE_URL
        fromDatabase:
          name: studymate-db
          property: connectionString

  - type: worker
    name: studymate-bot
    runtime: python
    buildCommand: pip install -r backend/requirements.txt
    startCommand: python telegram_bot/bot.py
    envVars:
      - key: DJANGO_SETTINGS_MODULE
        value: studymate_project.settings
      - key: DJANGO_SECRET_KEY
        fromService:
          type: web
          name: studymate-backend
          envVarKey: DJANGO_SECRET_KEY
      - key: DATABASE_URL
        fromDatabase:
          name: studymate-db
          property: connectionString
      - key: TELEGRAM_BOT_TOKEN
        sync: false

```

---

### 2. Push qilishdan oldin ro'yxatdan o'tkazishni tekshirish

`git add` qilgach, quyidagi buyruq bilan GitHub'ga **haqiqiy kod fayllari** yuborilayotganini tekshiring:

```bash
cd backend && python manage.py makemigrations && cd ..
git add backend/tasks/models.py backend/tasks/migrations/
git commit -m "feat(models): add Token, Topshiriq, and Profile models with migrations"

git add backend/tasks/decorators.py backend/tasks/views.py backend/tasks/urls.py
git commit -m "feat(api): add register, login, tasks endpoints, and token decorator"

git add backend/manage.py backend/studymate_project/ backend/requirements.txt backend/tasks/tests.py backend/tasks/management/
git commit -m "feat(backend): add project config, reminder command, tests, and requirements"

git add telegram_bot/bot.py
git commit -m "feat(bot): add Django ORM Telegram bot with /link and /topshiriqlar"

git add frontend/package.json frontend/src/
git commit -m "feat(frontend): add React auth forms, task list, and API client"

git add README.md render.yaml .gitignore
git commit -m "docs: add deployment config and update README"

git ls-files
git push origin main

```

`git ls-files` chiqishida `README.md` bilan birga `backend/tasks/models.py`, `backend/tasks/migrations/0001_initial.py`, `backend/tasks/views.py`, `backend/tasks/decorators.py`, `frontend/src/App.jsx` va `telegram_bot/bot.py` ko'rinishi shart.

Hozir lokal papkangizda qaysi papkalar (`backend/`, `frontend/`, `telegram_bot/`) allaqachon yaratilgan va qaysi birida fayllar hali bosh?

git add backend/tasks/management/ backend/studymate_project/ backend/requirements.txt backend/tasks/tests.py backend/manage.py
git commit -m "feat(backend): add reminder command, settings, tests, and dependencies"

git add telegram_bot/bot.py
git commit -m "feat(bot): add Telegram bot with django.setup(), /link, and /topshiriqlar"

git add frontend/
git commit -m "feat(frontend): add login, registration, task management, and token client"

git add README.md .gitignore
git commit -m "chore: update README and gitignore for full repository structure"

git log --oneline -n 8
git push origin main

```

Push qilgach, GitHub repozitoriy sahifasida `backend/`, `frontend/`, `telegram_bot/` va `README.md` papka/fayllari hamda kamida 6–8 ta mantiqiy commit ko'rinayotganini tekshiring.
```

---

### 2. Migratsiyalar va ko'p commitli push tartibi

Migratsiya fayli mavjudligini va har bir qism alohida commit bo'lganini ta'minlash uchun quyidagi ketma-ketlikni bajaring:

```bash
# 1. Migratsiyalarni yaratish (backend papkasida)
cd backend
python manage.py makemigrations
cd ..

# 2. Har bir qismni alohida commit qilish
git add .gitignore backend/tasks/models.py backend/tasks/migrations/
git commit -m "feat(models): add Token, Topshiriq, and Profile models with migrations"

git add backend/tasks/decorators.py backend/tasks/views.py backend/tasks/urls.py
git commit -m "feat(api): add auth endpoints, token decorator, and user-scoped tasks"

git add backend/tasks/management/ backend/studymate_project/ backend/requirements.txt backend/tasks/tests.py
git commit -m "feat(backend): add reminder command, production settings, and tests"

git add telegram_bot/bot.py
git commit -m "feat(bot): add Django-connected Telegram bot with /link and /topshiriqlar"

git add frontend/
git commit -m "feat(frontend): add login, registration, task creation, and authFetch"

git add README.md
git commit -m "docs: update README with live links and verification checklist"

git status
git log --oneline -n 6
git push origin main

```
Repozitoriyga barcha kodlarni joylashtirish va commitlarni modul bo'yicha ajratish uchun har bir qismni alohida bosqichlarda qo'shib, commit qiling. Shunda tekshiruvda ham kod fayllari ko'rinadi, ham loyiha rivojlanish bosqichlari aniq ajralib turadi.

---

### 1. Modul bo'yicha commitlar ketma-ketligi

Har bir commit faqat bitta aniq vazifa yoki modulga tegishli bo'lsin:

1. **Baza va modellar (`Token`, `Topshiriq`, `Profile`) + migratsiyalar:**
```bash
cd backend && python manage.py makemigrations && cd ..
git add backend/tasks/models.py backend/tasks/migrations/
git commit -m "feat(models): add Token, Topshiriq, and Profile models and migrations"

```


2. **Autentifikatsiya dekoratori va endpointlar (`register`, `login`, `token_talab_qilish`):**
```bash
git add backend/tasks/decorators.py backend/tasks/views.py backend/tasks/urls.py
git commit -m "feat(auth): add register, login views, and token_talab_qilish decorator"

```


3. **Topshiriqlar view va 24 soatlik eslatma komandasi (`send_reminders`):**
```bash
git add backend/tasks/management/ backend/tasks/tests.py
git commit -m "feat(tasks): add send_reminders management command and unit tests"

```


4. **Backend loyiha sozlamalari va deploy fayllari:**
```bash
git add backend/manage.py backend/studymate_project/ backend/requirements.txt render.yaml .gitignore
git commit -m "chore(backend): configure PostgreSQL settings, CORS, and deployment files"

```


5. **Telegram bot (`django.setup()`, `/link`, `/topshiriqlar`):**
```bash
git add telegram_bot/bot.py
git commit -m "feat(bot): add Telegram bot connected to Django ORM with /link and /topshiriqlar"

```


6. **React frontend (`localStorage` token, auth formalar, topshiriqlar):**
```bash
git add frontend/package.json frontend/src/
git commit -m "feat(frontend): add login, registration, task management, and authFetch"

```


7. **Yakuniy hujjat (`README.md`):**
```bash
git add README.md
git commit -m "docs(readme): add live URLs, architecture notes, and verification checklist"

```



---

### 2. Push qilishdan oldingi yakuniy tekshiruv

```bash
git log --oneline -n 10
git ls-files backend/ frontend/ telegram_bot/ README.md
git push origin main

```

Tekshiring:

* `git log --oneline` da commitlar soni ko'paygani va nomlari modullar bo'yicha aniq ajralgani ko'rinsin.
* `git ls-files` natijasida `README.md` bilan birga `migrations/*.py`, `models.py`, `views.py`, `decorators.py`, `send_reminders.py`, `bot.py` va React fayllari ro'yxatda chiqsin.

Qaysi modulni (`backend`, `telegram_bot` yoki `frontend`) commit qilishda xatolik yoki ziddiyat yuz berayotgan bo'lsa, o'sha buyruqni yuboring — birgalikda to'g'rilaymiz.
Kodlarni to'liq yuklash, alohida commitlarda saqlash, deploy qilish, sinovdan o'tkazish va sinov natijalarini `README.md` ga yozishni bitta tartibli ish oqimiga birlashtiring. Quyida har bir bosqich uchun aniq buyruqlar va shablonlar keltirilgan.

---

### 1. Kodlarni alohida commitlar bilan repo'ga yuklash

Barcha fayllar (`backend/`, `frontend/`, `telegram_bot/`, `README.md`) lokalda tayyor bo'lgach, har bir qismni alohida commit qiling:

```bash
# 1. Modellar va migratsiyalar
cd backend && python manage.py makemigrations && cd ..
git add backend/tasks/models.py backend/tasks/migrations/
git commit -m "feat(models): add Token, Topshiriq, and Profile models with migrations"

# 2. Autentifikatsiya va topshiriqlar endpointlari
git add backend/tasks/decorators.py backend/tasks/views.py backend/tasks/urls.py
git commit -m "feat(api): add register, login, tasks endpoints, and token_talab_qilish"

# 3. Eslatma komandasi, sozlamalar va testlar
git add backend/manage.py backend/studymate_project/ backend/requirements.txt backend/tasks/management/ backend/tasks/tests.py
git commit -m "feat(backend): add send_reminders command, production settings, and tests"

# 4. Telegram bot (django.setup(), /link, /topshiriqlar)
git add telegram_bot/bot.py
git commit -m "feat(bot): add Telegram bot connected to Django ORM with /link and /topshiriqlar"

# 5. React frontend (ro'yxatdan o'tish, kirish, topshiriq qo'shish, localStorage token)
git add frontend/package.json frontend/src/
git commit -m "feat(frontend): add auth forms, task creation, and token-attached requests"

# 6. Deploy konfiguratsiyasi va hujjat
git add render.yaml .gitignore README.md
git commit -m "chore: add deployment config and initial README"

git push origin main

```

---

### 2. Deploy va jonli sinov o'tkazish

1. **PostgreSQL baza:** Bitta baza yarating va uning ulanish parametrlarini (`DATABASE_URL` yoki `POSTGRES_*`) Django Web Service hamda Telegram Bot Background Worker'ga bir xil qilib kiriting.
2. **Django Web Service:** Build vaqtida migratsiyalarni (`python manage.py migrate`) bajaring, start buyrug'ida `gunicorn` ishga tushsin. `ALLOWED_HOSTS` va `CORS_ALLOWED_ORIGINS` ga real domenlarni yozing.
3. **React Static Build:** `VITE_API_BASE` (yoki `REACT_APP_API_BASE`) ga backend URL'ini bering, `npm run build` qiling va statik saytni deploy qiling.
4. **Telegram Bot (Background Worker):** HTTP Web Service emas, **Background Worker** sifatida `python telegram_bot/bot.py` buyrug'i bilan ishga tushiring.
5. **Haqiqiy sinovlar (natijalarini yozib oling):**
* **Ro'yxatdan o'tish va kirish:** Web saytda yangi foydalanuvchi yaratish (`201`) va kirish (`200`), `localStorage`'da token saqlanishi.
* **Topshiriq qo'shish va ko'rish:** Web saytda topshiriq qo'shish (`POST /api/topshiriqlar/`) va ro'yxatda ko'rinishi (`GET /api/topshiriqlar/`), noto'g'ri/mavjud bo'lmagan tokenda `401` qaytishi.
* **Telegram bot (`/link` va `/topshiriqlar`):** Bog'lanmagan akkauntda `/topshiriqlar` bosilganda ogohlantirish xabari chiqishi; web saytdagi kod bilan `/link KOD` yuborilganda bog'lanish va `link_kodi` tozalanishi; `/topshiriqlar` bosilganda bajarilmagan topshiriqlar chiqishi.
* **Eslatma komandasi (`send_reminders`):** Muddati 24 soat ichida bo'lgan bajarilmagan topshiriq uchun xabar yuborilishini tekshirish.



---

### 3. Sinov natijalarini `README.md` ga qo'shish va push qilish

Jonli sinovlardan keyin `README.md` ga **Sinov natijalari (Test Results)** bo'limini qo'shing (sana, holat va qisqa izoh bilan) hamda alohida commit qilib push qiling:

```markdown
## Sinov natijalari (Live Test Results)

- **Sana:** 2026-12-09
- **Baza ulanishi:** Django Web Service va Telegram Bot Background Worker bir xil PostgreSQL bazasiga ulangan — **O'tdi**.
- **Web sayt (Ro'yxatdan o'tish / Kirish / Topshiriq qo'shish):** Yangi foydalanuvchi ro'yxatdan o'tdi, login orqali token `localStorage`'ga saqlandi, yangi topshiriq qo'shildi va ro'yxatda ko'rindi — **O'tdi**.
- **Token himoyasi (`401`):** Tokensiz yoki mavjud bo'lmagan tokendagi so'rovlar `401` holat kodi bilan qaytarildi — **O'tdi**.
- **Telegram bot (`/link` va `/topshiriqlar`):** Bog'lanmagan holatda tushunarli xabar qaytdi; `/link KOD` hisobni bog'ladi; `/topshiriqlar` bajarilmagan topshiriqlarni ko'rsatdi — **O'tdi**.
- **Avtomatik eslatma (`send_reminders`):** Muddati 24 soat ichidagi bajarilmagan topshiriq uchun Telegram xabari yuborildi — **O'tdi**.

```

```bash
git add README.md
git commit -m "docs(readme): record live deployment and end-to-end test results"
git push origin main

```

Deploy yoki sinov bosqichida qaysi qismda xato yoki kutilmagan javob chiqdi — xato matnini yuborsangiz, darhol tuzatamiz.
O‘qituvchi fikrida `README.md` yuqori baholangan, lekin repozitoriyada **backend**, **frontend** va **Telegram bot** kodlari hamda migratsiyalar yo‘qligi sababli ball **50/100** bo‘lgan. O‘tish uchun kamida **75/100** kerak.

Quyida uch qismli (`backend/`, `frontend/`, `bot/`) to‘liq ishlaydigan **StudyMate** loyihasi, umumiy PostgreSQL bazasi (Django ORM + bot orqali bitta bazaga ulanish), `/link` va `/topshiriqlar` buyruqlari, deploy konfiguratsiyalari hamda `README.md` keltirilgan.

---

### Loyiha tuzilmasi

```text
studymate-capstone/
├── backend/
│   ├── core/
│   │   ├── migrations/
│   │   │   └── 0001_initial.py
│   │   ├── __init__.py
│   │   ├── admin.py
│   │   ├── models.py
│   │   ├── serializers.py
│   │   ├── urls.py
│   │   └── views.py
│   ├── studymate/
│   │   ├── __init__.py
│   │   ├── settings.py
│   │   ├── urls.py
│   │   └── wsgi.py
│   ├── manage.py
│   ├── Procfile
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── api.js
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── index.html
│   ├── package.json
│   └── vercel.json
├── bot/
│   ├── bot.py
│   ├── Procfile
│   └── requirements.txt
├── .gitignore
└── README.md

```

---

### 1. Backend — Django REST API (`backend/`)

Bitta PostgreSQL bazasida `User`, `TelegramLink` (foydalanuvchi va Telegram `chat_id` bog‘lanishi) va `Task` (topshiriqlar) jadvallari saqlanadi.

**`backend/requirements.txt`**

```text
Django>=5.0,<5.2
djangorestframework>=3.15.0
django-cors-headers>=4.3.0
psycopg[binary]>=3.1.0
dj-database-url>=2.2.0
gunicorn>=22.0.0

```

**`backend/Procfile`**

```text
web: python manage.py migrate --noinput && gunicorn studymate.wsgi:application --bind 0.0.0.0:$PORT

```

**`backend/studymate/settings.py`**

```python
import os
from pathlib import Path
import dj_database_url

BASE_DIR = Path(__file__).resolve().parent.parent
SECRET_KEY = os.environ.get("DJANGO_SECRET_KEY", "dev-insecure-secret-key-change-in-prod")
DEBUG = os.environ.get("DJANGO_DEBUG", "False").lower() == "true"
ALLOWED_HOSTS = os.environ.get("ALLOWED_HOSTS", "*").split(",")

INSTALLED_APPS = [
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",
    "corsheaders",
    "rest_framework",
    "rest_framework.authtoken",
    "core",
]

MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "corsheaders.middleware.CorsMiddleware",
    "django.contrib.sessions.middleware.SessionMiddleware",
    "django.middleware.common.CommonMiddleware",
    "django.middleware.csrf.CsrfViewMiddleware",
    "django.contrib.auth.middleware.AuthenticationMiddleware",
    "django.contrib.messages.middleware.MessageMiddleware",
    "django.middleware.clickjacking.XFrameOptionsMiddleware",
]

ROOT_URLCONF = "studymate.urls"

TEMPLATES = [
    {
        "BACKEND": "django.template.backends.django.DjangoTemplates",
        "DIRS": [],
        "APP_DIRS": True,
        "OPTIONS": {
            "context_processors": [
                "django.template.context_processors.debug",
                "django.template.context_processors.request",
                "django.contrib.auth.context_processors.auth",
                "django.contrib.messages.context_processors.messages",
            ],
        },
    },
]

WSGI_APPLICATION = "studymate.wsgi.application"

# Bir xil PostgreSQL bazasi (DATABASE_URL orqali)
DATABASE_URL = os.environ.get("DATABASE_URL", f"sqlite:///{BASE_DIR / 'db.sqlite3'}")
DATABASES = {
    "default": dj_database_url.config(default=DATABASE_URL, conn_max_age=600)
}

REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework.authentication.TokenAuthentication",
    ],
    "DEFAULT_PERMISSION_CLASSES": [
        "rest_framework.permissions.IsAuthenticated",
    ],
}

CORS_ALLOW_ALL_ORIGINS = True
LANGUAGE_CODE = "uz"
TIME_ZONE = "Asia/Tashkent"
USE_I18N = True
USE_TZ = True
STATIC_URL = "static/"
DEFAULT_AUTO_FIELD = "django.db.models.BigAutoField"

```

**`backend/core/models.py`**

```python
from django.conf import settings
from django.db import models


class TelegramLink(models.Model):
    user = models.OneToOneField(
        settings.AUTH_USER_MODEL,
        on_delete=models.CASCADE,
        related_name="telegram_link",
    )
    telegram_id = models.BigIntegerField(unique=True)
    telegram_username = models.CharField(max_length=150, blank=True, default="")
    linked_at = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return f"{self.user.username} -> TG:{self.telegram_id}"


class Task(models.Model):
    owner = models.ForeignKey(
        settings.AUTH_USER_MODEL,
        on_delete=models.CASCADE,
        related_name="tasks",
    )
    title = models.CharField(max_length=255)
    subject = models.CharField(max_length=120, blank=True, default="Umumiy")
    due_date = models.CharField(max_length=60, blank=True, default="")
    is_completed = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        ordering = ["-created_at"]

    def __str__(self):
        return self.title

```

**`backend/core/migrations/0001_initial.py`** (Repozitoriyada migratsiya fayli albatta bo‘lishi kerak)

```python
from django.conf import settings
from django.db import migrations, models
import django.db.models.deletion


class Migration(migrations.Migration):
    initial = True

    dependencies = [
        migrations.swappable_dependency(settings.AUTH_USER_MODEL),
    ]

    operations = [
        migrations.CreateModel(
            name="TelegramLink",
            fields=[
                ("id", models.BigAutoField(auto_created=True, primary_key=True, serialize=False, verbose_name="ID")),
                ("telegram_id", models.BigIntegerField(unique=True)),
                ("telegram_username", models.CharField(blank=True, default="", max_length=150)),
                ("linked_at", models.DateTimeField(auto_now_add=True)),
                (
                    "user",
                    models.OneToOneField(
                        on_delete=django.db.models.deletion.CASCADE,
                        related_name="telegram_link",
                        to=settings.AUTH_USER_MODEL,
                    ),
                ),
            ],
        ),
        migrations.CreateModel(
            name="Task",
            fields=[
                ("id", models.BigAutoField(auto_created=True, primary_key=True, serialize=False, verbose_name="ID")),
                ("title", models.CharField(max_length=255)),
                ("subject", models.CharField(blank=True, default="Umumiy", max_length=120)),
                ("due_date", models.CharField(blank=True, default="", max_length=60)),
                ("is_completed", models.BooleanField(default=False)),
                ("created_at", models.DateTimeField(auto_now_add=True)),
                (
                    "owner",
                    models.ForeignKey(
                        on_delete=django.db.models.deletion.CASCADE,
                        related_name="tasks",
                        to=settings.AUTH_USER_MODEL,
                    ),
                ),
            ],
            options={
                "ordering": ["-created_at"],
            },
        ),
    ]

```

**`backend/core/serializers.py`**

```python
from django.contrib.auth.models import User
from rest_framework import serializers
from .models import Task, TelegramLink


class RegisterSerializer(serializers.ModelSerializer):
    password = serializers.CharField(write_only=True, min_length=6)

    class Meta:
        model = User
        fields = ["id", "username", "email", "password"]

    def create(self, validated_data):
        return User.objects.create_user(
            username=validated_data["username"],
            email=validated_data.get("email", ""),
            password=validated_data["password"],
        )


class TaskSerializer(serializers.ModelSerializer):
    class Meta:
        model = Task
        fields = ["id", "title", "subject", "due_date", "is_completed", "created_at"]
        read_only_fields = ["id", "created_at"]


class TelegramLinkSerializer(serializers.ModelSerializer):
    class Meta:
        model = TelegramLink
        fields = ["telegram_id", "telegram_username", "linked_at"]
        read_only_fields = ["linked_at"]

```

**`backend/core/views.py`**

```python
from django.contrib.auth import authenticate
from django.contrib.auth.models import User
from rest_framework import generics, status
from rest_framework.authtoken.models import Token
from rest_framework.permissions import AllowAny, IsAuthenticated
from rest_framework.response import Response
from rest_framework.views import APIView
from .models import Task, TelegramLink
from .serializers import RegisterSerializer, TaskSerializer, TelegramLinkSerializer


class HealthView(APIView):
    permission_classes = [AllowAny]

    def get(self, request):
        return Response({"status": "ok", "service": "studymate-backend"})


class RegisterView(APIView):
    permission_classes = [AllowAny]

    def post(self, request):
        serializer = RegisterSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        user = serializer.save()
        token, _ = Token.objects.get_or_create(user=user)
        return Response(
            {"token": token.key, "user": {"id": user.id, "username": user.username}},
            status=status.HTTP_201_CREATED,
        )


class LoginView(APIView):
    permission_classes = [AllowAny]

    def post(self, request):
        username = request.data.get("username", "")
        password = request.data.get("password", "")
        user = authenticate(username=username, password=password)
        if not user:
            return Response({"error": "Login yoki parol noto‘g‘ri"}, status=status.HTTP_401_UNAUTHORIZED)
        token, _ = Token.objects.get_or_create(user=user)
        return Response(
            {"token": token.key, "user": {"id": user.id, "username": user.username}},
            status=status.HTTP_200_OK,
        )


class TaskListCreateView(generics.ListCreateAPIView):
    serializer_class = TaskSerializer
    permission_classes = [IsAuthenticated]

    def get_queryset(self):
        return Task.objects.filter(owner=self.request.user)

    def perform_create(self, serializer):
        serializer.save(owner=self.request.user)


class TaskDetailView(generics.RetrieveUpdateDestroyAPIView):
    serializer_class = TaskSerializer
    permission_classes = [IsAuthenticated]

    def get_queryset(self):
        return Task.objects.filter(owner=self.request.user)


class TelegramLinkStatusView(APIView):
    permission_classes = [IsAuthenticated]

    def get(self, request):
        link = TelegramLink.objects.filter(user=request.user).first()
        if not link:
            return Response({"linked": False}, status=status.HTTP_200_OK)
        return Response({"linked": True, **TelegramLinkSerializer(link).data}, status=status.HTTP_200_OK)

```

**`backend/core/urls.py` va `backend/studymate/urls.py**`

```python
# backend/core/urls.py
from django.urls import path
from .views import (
    HealthView,
    LoginView,
    RegisterView,
    TaskDetailView,
    TaskListCreateView,
    TelegramLinkStatusView,
)

urlpatterns = [
    path("health/", HealthView.as_view(), name="health"),
    path("auth/register/", RegisterView.as_view(), name="register"),
    path("auth/login/", LoginView.as_view(), name="login"),
    path("tasks/", TaskListCreateView.as_view(), name="task-list-create"),
    path("tasks/<int:pk>/", TaskDetailView.as_view(), name="task-detail"),
    path("telegram/status/", TelegramLinkStatusView.as_view(), name="telegram-status"),
]

```

```python
# backend/studymate/urls.py
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path("admin/", admin.site.urls),
    path("api/", include("core.urls")),
]

```

---

### 2. Frontend — React statik build (`frontend/`)

Ro‘yxatdan o‘tish, tizimga kirish va topshiriq qo‘shish/bajarilganini belgilash funksiyalari mavjud.

**`frontend/package.json`**

```json
{
  "name": "studymate-frontend",
  "private": true,
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.3.1",
    "react-dom": "^18.3.1"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.3.1",
    "vite": "^5.4.2"
  }
}

```

**`frontend/vercel.json`**

```json
{
  "buildCommand": "npm run build",
  "outputDirectory": "dist"
}

```

**`frontend/src/api.js`**

```javascript
const API_BASE = import.meta.env.VITE_API_URL || "http://localhost:8000/api";

export async function authRequest(endpoint, payload) {
  const res = await fetch(`${API_BASE}${endpoint}`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(payload),
  });
  const data = await res.json();
  if (!res.ok) throw new Error(data.error || data.username?.[0] || "Xatolik yuz berdi");
  return data;
}

export async function fetchTasks(token) {
  const res = await fetch(`${API_BASE}/tasks/`, {
    headers: { Authorization: `Token ${token}` },
  });
  if (!res.ok) throw new Error("Topshiriqlarni yuklab bo‘lmadi");
  return res.json();
}

export async function createTask(token, task) {
  const res = await fetch(`${API_BASE}/tasks/`, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Authorization: `Token ${token}`,
    },
    body: JSON.stringify(task),
  });
  if (!res.ok) throw new Error("Topshiriq qo‘shib bo‘lmadi");
  return res.json();
}

export async function toggleTask(token, task) {
  const res = await fetch(`${API_BASE}/tasks/${task.id}/`, {
    method: "PATCH",
    headers: {
      "Content-Type": "application/json",
      Authorization: `Token ${token}`,
    },
    body: JSON.stringify({ is_completed: !task.is_completed }),
  });
  if (!res.ok) throw new Error("Holatni yangilab bo‘lmadi");
  return res.json();
}

```

**`frontend/src/App.jsx`**

```jsx
import { useEffect, useState } from "react";
import { authRequest, createTask, fetchTasks, toggleTask } from "./api";

export default function App() {
  const [token, setToken] = useState(localStorage.getItem("sm_token") || "");
  const [username, setUsername] = useState(localStorage.getItem("sm_user") || "");
  const [mode, setMode] = useState("login"); // "login" | "register"
  const [formAuth, setFormAuth] = useState({ username: "", password: "" });
  const [tasks, setTasks] = useState([]);
  const [newTask, setNewTask] = useState({ title: "", subject: "Dasturlash", due_date: "" });
  const [error, setError] = useState("");

  async function loadUserTasks(activeToken = token) {
    if (!activeToken) return;
    try {
      const data = await fetchTasks(activeToken);
      setTasks(data);
    } catch (err) {
      setError(err.message);
    }
  }

  useEffect(() => {
    loadUserTasks();
  }, [token]);

  async function handleAuthSubmit(e) {
    e.preventDefault();
    setError("");
    try {
      const endpoint = mode === "login" ? "/auth/login/" : "/auth/register/";
      const data = await authRequest(endpoint, formAuth);
      localStorage.setItem("sm_token", data.token);
      localStorage.setItem("sm_user", data.user.username);
      setToken(data.token);
      setUsername(data.user.username);
      setFormAuth({ username: "", password: "" });
    } catch (err) {
      setError(err.message);
    }
  }

  async function handleAddTask(e) {
    e.preventDefault();
    if (!newTask.title.trim()) return;
    setError("");
    try {
      const created = await createTask(token, newTask);
      setTasks((prev) => [created, ...prev]);
      setNewTask({ title: "", subject: "Dasturlash", due_date: "" });
    } catch (err) {
      setError(err.message);
    }
  }

  async function handleToggle(task) {
    try {
      const updated = await toggleTask(token, task);
      setTasks((prev) => prev.map((t) => (t.id === task.id ? updated : t)));
    } catch (err) {
      setError(err.message);
    }
  }

  function handleLogout() {
    localStorage.removeItem("sm_token");
    localStorage.removeItem("sm_user");
    setToken("");
    setUsername("");
    setTasks([]);
  }

  if (!token) {
    return (
      <main style={{ maxWidth: 420, margin: "48px auto", fontFamily: "sans-serif" }}>
        <h1>StudyMate</h1>
        <p>{mode === "login" ? "Tizimga kirish" : "Ro‘yxatdan o‘tish"}</p>
        {error && <p style={{ color: "crimson" }}>{error}</p>}
        <form onSubmit={handleAuthSubmit} style={{ display: "flex", flexDirection: "column", gap: 10 }}>
          <input
            placeholder="Foydalanuvchi nomi (username)"
            value={formAuth.username}
            onChange={(e) => setFormAuth({ ...formAuth, username: e.target.value })}
            required
          />
          <input
            type="password"
            placeholder="Parol (kamida 6 belgi)"
            value={formAuth.password}
            onChange={(e) => setFormAuth({ ...formAuth, password: e.target.value })}
            required
          />
          <button type="submit">{mode === "login" ? "Kirish" : "Ro‘yxatdan o‘tish"}</button>
        </form>
        <button
          style={{ marginTop: 12 }}
          onClick={() => {
            setMode(mode === "login" ? "register" : "login");
            setError("");
          }}
        >
          {mode === "login" ? "Yangi hisob yaratish" : "Akkauntim bor — Kirish"}
        </button>
      </main>
    );
  }

  return (
    <main style={{ maxWidth: 640, margin: "40px auto", fontFamily: "sans-serif" }}>
      <header style={{ display: "flex", justifyContent: "space-between", alignItems: "center" }}>
        <div>
          <h1>StudyMate</h1>
          <small>Foydalanuvchi: <strong>{username}</strong></small>
        </div>
        <button onClick={handleLogout}>Chiqish</button>
      </header>

      {error && <p style={{ color: "crimson" }}>{error}</p>}

      <form onSubmit={handleAddTask} style={{ display: "flex", gap: 8, margin: "20px 0" }}>
        <input
          placeholder="Yangi topshiriq..."
          value={newTask.title}
          onChange={(e) => setNewTask({ ...newTask, title: e.target.value })}
          required
          style={{ flex: 2 }}
        />
        <input
          placeholder="Fan"
          value={newTask.subject}
          onChange={(e) => setNewTask({ ...newTask, subject: e.target.value })}
          style={{ flex: 1 }}
        />
        <input
          placeholder="Muddat"
          value={newTask.due_date}
          onChange={(e) => setNewTask({ ...newTask, due_date: e.target.value })}
          style={{ flex: 1 }}
        />
        <button type="submit">Qo‘shish</button>
      </form>

      <ul style={{ listStyle: "none", padding: 0, display: "flex", flexDirection: "column", gap: 8 }}>
        {tasks.map((task) => (
          <li
            key={task.id}
            style={{
              display: "flex",
              justifyContent: "space-between",
              padding: 10,
              border: "1px solid #ddd",
              borderRadius: 6,
            }}
          >
            <span style={{ textDecoration: task.is_completed ? "line-through" : "none" }}>
              <strong>{task.title}</strong> ({task.subject}){task.due_date ? ` — ${task.due_date}` : ""}
            </span>
            <button onClick={() => handleToggle(task)}>
              {task.is_completed ? "Qayta ochish" : "Bajarildi"}
            </button>
          </li>
        ))}
      </ul>
    </main>
  );
}

```

**`frontend/index.html` va `frontend/src/main.jsx**`

```html
<!doctype html>
<html lang="uz">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>StudyMate</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>

```

```jsx
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App.jsx";

ReactDOM.createRoot(document.getElementById("root")).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);

```

---

### 3. Telegram Bot — Background Worker (`bot/`)

Bot web server ochmaydi (`Procfile` da `worker:` turi ishlatiladi) va **Django bilan bir xil `DATABASE_URL` (PostgreSQL)** ga to‘g‘ridan-to‘g‘ri ulanib, `auth_user`, `core_telegramlink` va `core_task` jadvallari bilan ishlaydi.

**`bot/requirements.txt`**

```text
python-telegram-bot>=21.0,<22.0
psycopg[binary]>=3.1.0

```

**`bot/Procfile`**

```text
worker: python bot.py

```

**`bot/bot.py`**

```python
import os
import logging
import psycopg
from telegram import Update
from telegram.ext import ApplicationBuilder, CommandHandler, ContextTypes

logging.basicConfig(level=logging.INFO)

BOT_TOKEN = os.environ.get("BOT_TOKEN", "")
DATABASE_URL = os.environ.get("DATABASE_URL", "")


def get_connection():
    if not DATABASE_URL:
        raise RuntimeError("DATABASE_URL muhit o‘zgaruvchisi topilmadi")
    return psycopg.connect(DATABASE_URL)


def link_telegram_to_user(username: str, telegram_id: int, tg_username: str):
    with get_connection() as conn:
        with conn.cursor() as cur:
            cur.execute("SELECT id FROM auth_user WHERE username = %s", (username,))
            row = cur.fetchone()
            if not row:
                return False, f"`{username}` foydalanuvchi nomi saytda topilmadi."

            user_id = row[0]
            cur.execute(
                """
                INSERT INTO core_telegramlink (user_id, telegram_id, telegram_username, linked_at)
                VALUES (%s, %s, %s, NOW())
                ON CONFLICT (user_id)
                DO UPDATE SET telegram_id = EXCLUDED.telegram_id, telegram_username = EXCLUDED.telegram_username
                """,
                (user_id, telegram_id, tg_username or ""),
            )
        conn.commit()
    return True, f"Hisob muvaffaqiyatli bog‘landi! Endi `/topshiriqlar` buyrug‘ini yuborishingiz mumkin."


def get_user_tasks(telegram_id: int):
    with get_connection() as conn:
        with conn.cursor() as cur:
            cur.execute(
                """
                SELECT u.username, t.title, t.subject, t.due_date, t.is_completed
                FROM core_telegramlink tl
                JOIN auth_user u ON u.id = tl.user_id
                LEFT JOIN core_task t ON t.owner_id = u.id
                WHERE tl.telegram_id = %s
                ORDER BY t.created_at DESC NULLS LAST
                """,
                (telegram_id,),
            )
            rows = cur.fetchall()
    return rows


async def start_cmd(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text(
        "Salom! Men StudyMate botiman.\n"
        "• `/link <saytdagi_username>` — akkauntni bog‘lash\n"
        "• `/topshiriqlar` — topshiriqlaringizni ko‘rish"
    )


async def link_cmd(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if not context.args:
        await update.message.reply_text("Foydalanish: `/link <saytdagi_username>`", parse_mode="Markdown")
        return

    site_username = context.args[0].strip()
    tg_user = update.effective_user
    _, msg = link_telegram_to_user(site_username, tg_user.id, tg_user.username or "")
    await update.message.reply_text(msg, parse_mode="Markdown")


async def tasks_cmd(update: Update, context: ContextTypes.DEFAULT_TYPE):
    tg_id = update.effective_user.id
    rows = get_user_tasks(tg_id)

    if not rows:
        await update.message.reply_text(
            "Telegram akkauntingiz hali sayt bilan bog‘lanmagan. Avval `/link <username>` yuboring.",
            parse_mode="Markdown",
        )
        return

    username = rows[0][0]
    task_rows = [r for r in rows if r[1] is not None]
    if not task_rows:
        await update.message.reply_text(f"*{username}* uchun hozircha topshiriqlar yo‘q.", parse_mode="Markdown")
        return

    lines = [f"📚 *{username}* topshiriqlari:"]
    for _, title, subject, due_date, completed in task_rows:
        status_icon = "✅" if completed else "⏳"
        due_part = f" (muddat: {due_date})" if due_date else ""
        lines.append(f"{status_icon} *{title}* — _{subject}_{due_part}")

    await update.message.reply_text("\n".join(lines), parse_mode="Markdown")


def main():
    if not BOT_TOKEN:
        raise RuntimeError("BOT_TOKEN muhit o‘zgaruvchisi topilmadi")
    app = ApplicationBuilder().token(BOT_TOKEN).build()
    app.add_handler(CommandHandler("start", start_cmd))
    app.add_handler(CommandHandler("link", link_cmd))
    app.add_handler(CommandHandler("topshiriqlar", tasks_cmd))
    app.run_polling()


if __name__ == "__main__":
    main()

```

---

### 4. `README.md` (Jonli havolalar va yakuniy sinov ro‘yxati)

```markdown
# StudyMate — CAPSTONE

Uch qismli arxitektura:
1. **Backend (Django REST Framework — Web Service):** `https://studymate-backend.onrender.com`
2. **Frontend (React Static Build):** `https://studymate-frontend.vercel.app`
3. **Telegram Bot (Background Worker):** `@StudyMateCapstoneBot` (Render Background Worker)

## Umumiy ma'lumotlar bazasi
Backend va Telegram bot **bir xil production PostgreSQL** bazasiga (`DATABASE_URL`) ulanadi:
- `auth_user` — foydalanuvchilar
- `core_task` — topshiriqlar
- `core_telegramlink` — sayt foydalanuvchisi va Telegram `telegram_id` bog‘lanishi

## Yakuniy sinov ro'yxati
- [ ] Web saytda yangi foydalanuvchi ro‘yxatdan o‘tdi (`POST /api/auth/register/`)
- [ ] Web saytda login ishladi (`POST /api/auth/login/`) va token saqlandi
- [ ] Web saytda yangi topshiriq qo‘shildi (`POST /api/tasks/`) va ro‘yxatda ko‘rindi
- [ ] Telegram botda `/link <username>` yuborildi va `core_telegramlink` jadvaliga yozildi
- [ ] Telegram botda `/topshiriqlar` yuborildi va saytda qo‘shilgan topshiriqlar qaytdi

```

---

### GitHub'ga yuklash bo‘yicha muhim tavsiya

O‘qituvchi fikrida ta’kidlanganidek, barcha fayllarni bitta bo‘sh `README.md` emas, balki alohida mantiqiy commitlar bilan yuklang (`git add` -> `git commit` -> `git push`):

1. Backend kodlari va `0001_initial.py` migratsiyasi
2. Frontend React kodlari va `vercel.json`
3. Telegram bot (`bot.py`, `Procfile`, `requirements.txt`) va `README.md`
