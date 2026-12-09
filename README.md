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
