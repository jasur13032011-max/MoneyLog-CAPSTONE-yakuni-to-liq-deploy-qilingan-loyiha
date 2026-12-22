# MoneyLog-CAPSTONE-yakuni-to-liq-deploy-qilingan-loyiha
**MoneyLog** loyihasini yakuniy capstone bosqichida production muhitga chiqarish (Flask **Web Service** + Telegram bot **Background Worker**, bitta **PostgreSQL** bazasiga ulangan holda) va `README.md` ni yangilash bo‘yicha to‘liq tartib quyida keltirilgan.

---

### 1. Mutlaq statik fayl yo‘llari va `DATABASE_URL` sozlamasi

Ishchi katalog (`cwd`) hosting muhitida har xil bo‘lishi mumkinligi sababli, statik (`static/`) va shablon (`templates/`) papkalari yo‘lini `os.path.dirname(os.path.abspath(__file__))` asosida qat’iy belgilang. Shuningdek, Render/Railway kabi platformalarda `postgres://` ko‘rinishida keladigan `DATABASE_URL` ni SQLAlchemy qo‘llaydigan `postgresql://` formatiga o‘tkazing.

#### `app/__init__.py` (yoki `run.py` / `config.py`)

```python
import os
from flask import Flask
from flask_sqlalchemy import SQLAlchemy

db = SQLAlchemy()


def normalize_database_url(raw_url: str | None) -> str:
    if not raw_url:
        raise RuntimeError("DATABASE_URL muhit o'zgaruvchisi topilmadi.")
    if raw_url.startswith("postgres://"):
        return raw_url.replace("postgres://", "postgresql://", 1)
    return raw_url


def create_app():
    base_dir = os.path.dirname(os.path.abspath(__file__))
    project_root = os.path.dirname(base_dir)

    static_folder = os.path.join(project_root, "static")
    template_folder = os.path.join(project_root, "templates")

    app = Flask(
        __name__,
        static_folder=static_folder,
        static_url_path="/static",
        template_folder=template_folder,
    )

    app.config["SECRET_KEY"] = os.getenv("SECRET_KEY", "dev-secret-change-in-prod")
    app.config["SQLALCHEMY_DATABASE_URI"] = normalize_database_url(
        os.getenv("DATABASE_URL")
    )
    app.config["SQLALCHEMY_TRACK_MODIFICATIONS"] = False

    db.init_app(app)

    # Blueprint va CLI komandalarni ulash
    # from app.routes import main_bp
    # app.register_blueprint(main_bp)

    return app

```

> Eslatma: Agar `static/` va `templates/` papkalaringiz `app/` ichida joylashgan bo‘lsa, `os.path.join(base_dir, "static")` va `os.path.join(base_dir, "templates")` ishlatiladi. Asosiysi — yo‘l har doim `os.path.dirname(os.path.abspath(__file__))` dan hisoblanadi.

---

### 2. Telegram bot (`bot.py` yoki `worker.py`) — Background Worker

Telegram bot polling rejimida alohida jarayon sifatida ishlaydi va **Web Service emas**, balki **Background Worker** sifatida ishga tushiriladi. U ham Flask bilan bir xil `DATABASE_URL` orqali production PostgreSQL bazasiga ulanadi.

#### `worker.py` namunasi

```python
import os
import re
from decimal import Decimal, InvalidOperation
import requests

from app import create_app, db
from app.models import Expense, User

app = create_app()


def parse_expense_text(text: str) -> tuple[Decimal | None, str]:
    """Masalan: 'tushlik 45000' yoki '45000 taksi' matnidan summa va izohni ajratadi."""
    match = re.search(r"(\d+(?:[.,]\d+)?)", text.replace(" ", ""))
    if not match:
        return None, text.strip()

    raw_num = match.group(1).replace(",", ".")
    try:
        amount = Decimal(raw_num)
    except InvalidOperation:
        return None, text.strip()

    if amount <= 0:
        return None, text.strip()

    note = text.replace(match.group(0), "", 1).strip() or "Xarajat"
    return amount, note


def get_or_create_telegram_user(chat_id: int, username: str | None) -> User:
    user = User.query.filter_by(telegram_chat_id=str(chat_id)).first()
    if not user:
        safe_name = username or f"tg_{chat_id}"
        user = User(
            username=safe_name,
            telegram_chat_id=str(chat_id),
            oylik_byudjet=0,
        )
        db.session.add(user)
        db.session.commit()
    return user


def handle_message(message: dict) -> None:
    chat = message.get("chat", {})
    chat_id = chat.get("id")
    text = (message.get("text") or "").strip()
    if not chat_id or not text:
        return

    bot_token = os.getenv("TELEGRAM_BOT_TOKEN")
    if not bot_token:
        return

    with app.app_context():
        user = get_or_create_telegram_user(chat_id, chat.get("username"))

        if text == "/start":
            reply = (
                "MoneyLog botiga xush kelibsiz!\n"
                "Xarajat qo'shish uchun matn yuboring, masalan:\n"
                "`tushlik 35000`"
            )
        else:
            amount, note = parse_expense_text(text)
            if amount is None:
                reply = (
                    "Summani aniqlab bo'lmadi. Masalan: `tushlik 35000` deb yozing."
                )
            else:
                expense = Expense(
                    user_id=user.id,
                    amount=amount,
                    category=note,
                )
                db.session.add(expense)
                db.session.commit()
                reply = f"Saqlandi: {note} — {amount:,.0f}"

        requests.post(
            f"https://api.telegram.org/bot{bot_token}/sendMessage",
            json={"chat_id": chat_id, "text": reply},
            timeout=10,
        )


def run_worker() -> None:
    bot_token = os.getenv("TELEGRAM_BOT_TOKEN")
    if not bot_token:
        raise RuntimeError("TELEGRAM_BOT_TOKEN muhit o'zgaruvchisi topilmadi.")

    offset = None
    api_url = f"https://api.telegram.org/bot{bot_token}/getUpdates"

    while True:
        params = {"timeout": 30}
        if offset is not None:
            params["offset"] = offset

        resp = requests.get(api_url, params=params, timeout=40)
        resp.raise_for_status()
        data = resp.json()

        for update in data.get("result", []):
            offset = update["update_id"] + 1
            if "message" in update:
                handle_message(update["message"])


if __name__ == "__main__":
    run_worker()

```

---

### 3. Hostingda ikki servisni bir xil PostgreSQL bazaga ulash

Masalan, Render yoki Railway’da:

1. **PostgreSQL** bazasini yarating va `Internal Database URL` (yoki `DATABASE_URL`) ni nusxalang.
2. **Web Service (Flask API + Frontend):**
* **Build Command:** `pip install -r requirements.txt && flask db upgrade`
* **Start Command:** `gunicorn run:app` (yoki `gunicorn "app:create_app()"`)
* **Env Vars:** `DATABASE_URL`, `SECRET_KEY`, `TELEGRAM_BOT_TOKEN`


3. **Background Worker (Telegram Bot):**
* **Build Command:** `pip install -r requirements.txt`
* **Start Command:** `python worker.py`
* **Env Vars:** xuddi o‘sha `DATABASE_URL`, `SECRET_KEY`, `TELEGRAM_BOT_TOKEN`



---

### 4. `README.md` namunasi (jonli havola va yakuniy sinov ro‘yxati bilan)

Loyihangiz ildizidagi `README.md` ni o‘z haqiqiy URL va repo manzilingiz bilan to‘ldiring:

```markdown
# MoneyLog

MoneyLog — oylik byudjetni nazorat qilish, xarajatlar hisobini yuritish va Telegram orqali byudjet ogohlantirishlari yuboruvchi Flask + PostgreSQL + Telegram Bot ilovasi.

## Jonli havola va repozitoriya
- **Jonli veb-ilova (Web Service):** https://your-moneylog-app.onrender.com
- **GitHub repozitoriya:** https://github.com/YOUR_USERNAME/MoneyLog

## Arxitektura
- **Web Service (Flask):** API marshrutlari, frontend sahifalar hamda `os.path.dirname(os.path.abspath(__file__))` asosida qurilgan mutlaq statik fayl yo'llari.
- **Background Worker (Telegram Bot):** foydalanuvchilardan matnli xarajatlarni qabul qilib, bazaga yozuvchi alohida fon jarayoni.
- **Ma'lumotlar bazasi (PostgreSQL):** Flask va Telegram bot bitta umumiy production PostgreSQL bazasiga ulangan.

## Yakuniy sinov ro'yxati (Final Verification Checklist)
- [ ] Flask ilovasi hostingda **Web Service** sifatida ishga tushgan va `/` bosh sahifasi `200 OK` qaytaradi.
- [ ] Barcha CSS va JS fayllar brauzerda `404` xatosiz yuklanadi (`static` yo'llari `os.path.abspath(__file__)` orqali berilgan).
- [ ] Telegram bot hostingda **Background Worker** (Web Service emas) sifatida ishlab turibdi.
- [ ] Flask va Telegram bot **bir xil production PostgreSQL** `DATABASE_URL` ga ulangan.
- [ ] Veb-sayt orqali xarajat qo'shilganda bazaga yoziladi va ro'yxatda ko'rinadi.
- [ ] Telegram botga matn yuborib (masalan, `tushlik 25000`) xarajat qo'shilganda shu yozuv PostgreSQL bazasida va veb-interfeysda aks etadi.
- [ ] `send-budget-alerts` CLI komandasi ishlaydi va oylik byudjetdan oshgan foydalanuvchilarga ogohlantirish yuboradi.
- [ ] Yakuniy topshirish uchun GitHub repository URL tayyor (`live_demo_url` alohida shart emas, butun repo tekshiriladi).

```

---

### 5. Topshirishdan oldingi tezkor tekshiruv

* Brauzerda **DevTools -> Network** oynasini ochib, sahifa yangilanganda CSS va JS so‘rovlari `200` qaytishini tasdiqlang.
* Telegram botga bitta yangi xarajat yuboring, so‘ng veb-sahifani yangilab o‘sha xarajat umumiy PostgreSQL bazasi orqali veb-interfeysda paydo bo‘lishini tekshiring.
* Topshirish oynasiga faqat **GitHub repository URL** ni kiriting (barcha kod — Flask, worker, migratsiya va `README.md` — repozitoriyada saqlangan bo‘lishi kerak).****
**MoneyLog** loyihasi uchun **Render** platformasida Flask **Web Service**, Telegram bot **Background Worker** hamda **PostgreSQL** ma’lumotlar bazasini birgalikda e’lon qiladigan `render.yaml` (Blueprint) faylini yaratamiz.

`render.yaml` orqali ikkala servis ham `fromDatabase` yordamida **bir xil PostgreSQL bazasiga** (`DATABASE_URL`) ulanadi va maxfiy kalitlar (`SECRET_KEY`, `TELEGRAM_BOT_TOKEN`) muhit o‘zgaruvchilari sifatida belgilanadi.

---

### `render.yaml` fayli

Loyiha ildiz papkasiga `render.yaml` faylini joylashtiring:

```yaml
services:
  # 1. Flask Web Service (API + Frontend)
  - type: web
    name: moneylog-web
    runtime: python
    plan: starter
    buildCommand: pip install -r requirements.txt && flask db upgrade
    startCommand: gunicorn "app:create_app()" --bind 0.0.0.0:$PORT
    envVars:
      - key: PYTHON_VERSION
        value: 3.11.9
      - key: FLASK_APP
        value: run.py
      - key: SECRET_KEY
        generateValue: true
      - key: DATABASE_URL
        fromDatabase:
          name: moneylog-db
          property: connectionString
      - key: TELEGRAM_BOT_TOKEN
        sync: false

  # 2. Telegram Bot Background Worker
  - type: worker
    name: moneylog-bot-worker
    runtime: python
    plan: starter
    buildCommand: pip install -r requirements.txt
    startCommand: python worker.py
    envVars:
      - key: PYTHON_VERSION
        value: 3.11.9
      - key: SECRET_KEY
        fromService:
          type: web
          name: moneylog-web
          envVarKey: SECRET_KEY
      - key: DATABASE_URL
        fromDatabase:
          name: moneylog-db
          property: connectionString
      - key: TELEGRAM_BOT_TOKEN
        sync: false

databases:
  # 3. Umumiy Production PostgreSQL bazasi
  - name: moneylog-db
    databaseName: moneylog
    user: moneylog_user
    plan: starter

```

---

### Asosiy sozlamalar va e’tiborli jihatlar

* **Bitta umumiy baza (`moneylog-db`):** `moneylog-web` ham, `moneylog-bot-worker` ham `fromDatabase` (`property: connectionString`) orqali bitta `DATABASE_URL` ga ulanadi.
* **Migratsiya (`flask db upgrade`):** Web Service build bosqichida bazadagi jadvallarni yangilaydi.
* **Worker turi (`type: worker`):** Telegram bot polling jarayoni HTTP port ochmaydi, shuning uchun `web` emas, `worker` sifatida e’lon qilingan.
* **`TELEGRAM_BOT_TOKEN` (`sync: false`):** Xavfsizlik nuqtai nazaridan token `render.yaml` ichida yozilmaydi — Render dashboardida Blueprint yaratilganda kiritiladi.

> Agar loyihangizda Flask obyekt nomi `app` bo‘lsa (`run.py` ichida `app = create_app()`), `startCommand` ni `gunicorn run:app --bind 0.0.0.0:$PORT` ko‘rinishida ham ishlatishingiz mumkin.
> **MoneyLog** Web Service (`moneylog-web`) va Background Worker (`moneylog-bot-worker`) loglarida PostgreSQL bazasiga ulanish yoki Telegram Bot API xatolarini tez aniqlash uchun quyidagi tekshiruv ketma-ketligidan foydalaning.

---

### 1. Ma’lumotlar bazasi (PostgreSQL) ulanish xatolarini tekshirish

Loglarda quyidagi alomatlar ko‘rinsa, muammo bazaga ulanishda bo‘ladi:

* `OperationalError` / `could not translate host name` / `connection refused` / `FATAL: password authentication failed`
* `DATABASE_URL` bo‘sh yoki noto‘g‘ri formatda (`postgres://` o‘rniga kutilmagan qiymat yoki bo‘sh satr)

**Tekshiruv qadamlari:**

1. **Ikkala servisdagi `DATABASE_URL` qiymatini solishtiring:** `moneylog-web` va `moneylog-bot-worker` bir xil `fromDatabase` (`connectionString`) manbasiga ulanganini tekshiring.
2. **Baza holati va tarmoqni tekshiring:** PostgreSQL servisi ishlayotganini (`Available`) va servislar bilan bir xil mintaqada/tarmoqda turganini ko‘ring.
3. **Migratsiya holatini tekshiring:** Web Service build loglarida `flask db upgrade` xatosiz o‘tganini va `expenses`, `users`, `budget_alert_logs` jadvallari mavjudligini tekshiring.
4. **SSL / URL normalizatsiyasini tekshiring:** `normalize_database_url()` `postgres://` ni `postgresql://` ga o‘tkazayotganini tasdiqlang.

---

### 2. Telegram Bot API xatolarini tekshirish

Loglarda quyidagi alomatlar ko‘rinsa, muammo Telegram API yoki bot tokenida bo‘ladi:

* `401 Unauthorized` yoki `Not Found` (`/bot<token>/...` yo‘lida noto‘g‘ri token)
* `409 Conflict` (`getUpdates` uchun boshqa joyda ham aynan shu bot token bilan polling ishlab turganini bildiradi)
* `403 Forbidden: bot was blocked by the user` yoki `chat not found` (`telegram_chat_id` noto‘g‘ri yoki foydalanuvchi botni bloklagan)
* `ReadTimeout` / `ConnectTimeout` / `429 Too Many Requests` (tarmoq kechikishi yoki rate limit)

**Tekshiruv qadamlari:**

1. **`TELEGRAM_BOT_TOKEN` mavjudligi va to‘g‘riligini tekshiring:** Web Service va Worker muhit o‘zgaruvchilarida bo‘sh joy yoki ortiqcha belgilar yo‘qligiga ishonch hosil qiling.
2. **Faqat bitta Background Worker ishlayotganini tekshiring:** `409 Conflict` chiqsa, eski yoki qo‘lda ishga tushirilgan boshqa bot jarayoni yo‘qligini tekshiring (`worker` turi bitta nusxada ishlashi kerak).
3. **`send-budget-alerts` va `worker.py` loglarini ajrating:**
* `worker.py` loglarida `getUpdates` xatolari kiruvchi xabarlarni olishda muammo borligini ko‘rsatadi.
* `send-budget-alerts` loglarida `Telegram xatosi (chat_id=...)` ogohlantirish yuborish bosqichidagi xatoni ko‘rsatadi.



---

### 3. Tezkor diagnostika jadvali

| Logdagi xato belgisi | Ehtimoliy sabab | Birinchi tekshiriladigan joy |
| --- | --- | --- |
| `could not connect` / `OperationalError` | `DATABASE_URL` noto‘g‘ri yoki DB o‘chiq | Web va Worker `Env Vars` -> `DATABASE_URL` |
| `relation "expenses" does not exist` | Migratsiya bajarilmagan | Web build loglari (`flask db upgrade`) |
| `401 Unauthorized` (Telegram) | `TELEGRAM_BOT_TOKEN` xato yoki bo‘sh | Web va Worker `Env Vars` -> `TELEGRAM_BOT_TOKEN` |
| `409 Conflict` (Telegram) | Bir xil token bilan ikki polling jarayoni | Worker jarayonlar soni va faol instanslar |
| `chat not found` / `403 Forbidden` | Noto‘g‘ri `telegram_chat_id` yoki bot bloklangan | `users.telegram_chat_id` qiymati |
**MoneyLog** loyihasida Flask Web Service (`gunicorn`), PostgreSQL (`psycopg2-binary`), migratsiyalar (`Flask-Migrate`), Telegram bot worker / HTTP so‘rovlar (`requests`) va testlar (`pytest`) uchun zarur Python paketlar ro‘yxati quyida keltirilgan.

---

### `requirements.txt`

```text
Flask>=3.0,<4.0
Flask-SQLAlchemy>=3.1,<4.0
Flask-Migrate>=4.0,<5.0
psycopg2-binary>=2.9,<3.0
gunicorn>=22.0,<24.0
requests>=2.31,<3.0
itsdangerous>=2.1,<3.0
python-dotenv>=1.0,<2.0

```

---

### `requirements-dev.txt` (testlar uchun alohida)

```text
-r requirements.txt
pytest>=8.0,<9.0

```

---

### Har bir paketning vazifasi

* **`Flask`:** Veb-ilova, marshrutlar va `flask` CLI buyruqlari (`send-budget-alerts`) uchun asosiy freymvork.
* **`Flask-SQLAlchemy`:** `User`, `Expense`, `BudgetAlertLog` modellarini boshqarish va `func.sum()` so‘rovlarini bajarish uchun ORM.
* **`Flask-Migrate`:** Alembic asosida baza migratsiyalarini (`flask db migrate`, `flask db upgrade`) yaratish va qo‘llash uchun.
* **`psycopg2-binary`:** Production muhitda PostgreSQL ma’lumotlar bazasiga ulanish drayveri.
* **`gunicorn`:** Hostingda Flask Web Service ni production rejimda ishga tushirish uchun WSGI server.
* **`requests`:** Telegram Bot API (`sendMessage`, `getUpdates`) bilan HTTP orqali ishlash uchun.
* **`itsdangerous`:** Bearer tokenlarni imzolash va tekshirish uchun (Flask bilan birga keladi, lekin ochiq ko‘rsatish ma’qul).
* **`python-dotenv`:** Lokal muhitda `.env` faylidan `DATABASE_URL` va `TELEGRAM_BOT_TOKEN` o‘qish uchun.
* **`pytest`:** CLI buyruqlari, marshrutlar va autentifikatsiya testlarini ishga tushirish uchun.

---

### O‘rnatish va versiyani qayd etish

Muhitga o‘rnatgach, haqiqiy o‘rnatilgan aniq versiyalarni qayd etib qo‘yishingiz mumkin:

```bash
pip install -r requirements.txt
pip freeze > requirements.lock.txt

```
**MoneyLog** loyihasidagi `worker.py` (Background Worker) va `commands.py` (`send-budget-alerts`) fayllari uchun `user_id`, `chat_id` va xato sababini (`error=...`) standart formatda chiqaruvchi umumiy loglash yordamchisini tuzamiz.

Bitta markazlashtirilgan format (`app/logging_utils.py`) ishlatilsa, Render/Railway loglarida qidirish va filtrlash oson bo‘ladi (masalan: `user_id=3 chat_id=123456789` yoki `error=...`).

---

### 1. Umumiy loglash moduli (`app/logging_utils.py`)

```python
import logging
import os
import sys


def get_logger(name: str) -> logging.Logger:
    """Standart vaqt, daraja va kontekst maydonlari bilan logger qaytaradi."""
    logger = logging.getLogger(name)
    if logger.handlers:
        return logger

    level_name = os.getenv("LOG_LEVEL", "INFO").upper()
    level = getattr(logging, level_name, logging.INFO)
    logger.setLevel(level)

    handler = logging.StreamHandler(sys.stdout)
    handler.setLevel(level)

    formatter = logging.Formatter(
        fmt="%(asctime)s | %(levelname)s | %(name)s | %(message)s",
        datefmt="%Y-%m-%d %H:%M:%S",
    )
    handler.setFormatter(formatter)

    logger.addHandler(handler)
    logger.propagate = False
    return logger


def format_ctx(
    user_id: int | str | None = None,
    chat_id: int | str | None = None,
    **extra,
) -> str:
    """Log qatori uchun user_id, chat_id va qo'shimcha kalit-qiymatlarni bir xil ko'rinishda tuzadi."""
    parts = [
        f"user_id={user_id if user_id is not None else '-'}",
        f"chat_id={chat_id if chat_id is not None else '-'}",
    ]
    for key, value in extra.items():
        if value is not None:
            parts.append(f"{key}={value}")
    return " ".join(parts)

```

---

### 2. `commands.py` loglash formati (`user_id`, `chat_id` va `error=...`)

`send-budget-alerts` ichida Telegram yuborishda, baza xatosida va muvaffaqiyatli yuborishda `format_ctx()` orqali `user_id`, `chat_id` va xato sababi aniq ko‘rsatiladi:

```python
from datetime import datetime, timezone
import os
import click
import requests
from sqlalchemy import extract, func
from sqlalchemy.exc import IntegrityError, SQLAlchemyError

from app import db
from app.logging_utils import format_ctx, get_logger
from app.models import BudgetAlertLog, Expense, User

DEFAULT_ALERT_THRESHOLDS = (100, 120, 150)
logger = get_logger("moneylog.commands")


def send_telegram_message(
    chat_id: str | None,
    text: str,
    user_id: int | str | None = None,
) -> tuple[bool, str | None]:
    """Telegram Bot API orqali xabar yuboradi; (muvaffaqiyat, xato_sababi) qaytaradi."""
    bot_token = os.getenv("TELEGRAM_BOT_TOKEN")
    if not bot_token:
        reason = "TELEGRAM_BOT_TOKEN o'rnatilmagan"
        logger.error(
            "%s event=telegram_send_failed error=%r",
            format_ctx(user_id=user_id, chat_id=chat_id),
            reason,
        )
        return False, reason

    if not chat_id:
        reason = "telegram_chat_id mavjud emas"
        logger.warning(
            "%s event=telegram_send_skipped error=%r",
            format_ctx(user_id=user_id, chat_id=chat_id),
            reason,
        )
        return False, reason

    url = f"https://api.telegram.org/bot{bot_token}/sendMessage"
    payload = {
        "chat_id": chat_id,
        "text": text,
        "parse_mode": "HTML",
    }

    try:
        response = requests.post(url, json=payload, timeout=10)
        response.raise_for_status()
        return True, None
    except requests.RequestException as exc:
        reason = f"{type(exc).__name__}: {exc}"
        logger.error(
            "%s event=telegram_send_failed error=%r",
            format_ctx(user_id=user_id, chat_id=chat_id),
            reason,
        )
        return False, reason


def get_reached_thresholds(
    spent: float, budget: float, thresholds: list[int] | tuple[int, ...] | None = None
) -> list[int]:
    if budget <= 0 or spent <= budget:
        return []

    active_thresholds = sorted(
        {int(t) for t in (thresholds or DEFAULT_ALERT_THRESHOLDS) if int(t) > 0}
    )
    if not active_thresholds:
        return []

    usage_percent = (spent / budget) * 100
    return [t for t in active_thresholds if usage_percent >= t]


def register_commands(app):
    @app.cli.command("send-budget-alerts")
    def send_budget_alerts():
        """Har bir foydalanuvchining shaxsiy oylik byudjet va chegaralari bo'yicha ogohlantirish yuboradi."""
        now = datetime.now(timezone.utc)
        current_year = now.year
        current_month = now.month

        users = User.query.all()
        alerts_sent = 0

        for user in users:
            chat_id = user.telegram_chat_id
            try:
                spent = (
                    db.session.query(func.sum(Expense.amount))
                    .filter(
                        Expense.user_id == user.id,
                        extract("year", Expense.created_at) == current_year,
                        extract("month", Expense.created_at) == current_month,
                    )
                    .scalar()
                    or 0
                )
            except SQLAlchemyError as exc:
                db.session.rollback()
                reason = f"{type(exc).__name__}: {exc}"
                logger.error(
                    "%s event=expense_sum_failed error=%r",
                    format_ctx(user_id=user.id, chat_id=chat_id),
                    reason,
                )
                continue

            budget = float(user.oylik_byudjet or 0)
            user_thresholds = (
                getattr(user, "alert_thresholds", None) or DEFAULT_ALERT_THRESHOLDS
            )
            reached_thresholds = get_reached_thresholds(
                float(spent), budget, user_thresholds
            )

            if not reached_thresholds:
                continue

            sent_rows = (
                db.session.query(BudgetAlertLog.threshold_percent)
                .filter(
                    BudgetAlertLog.user_id == user.id,
                    BudgetAlertLog.year == current_year,
                    BudgetAlertLog.month == current_month,
                )
                .all()
            )
            already_sent = {row.threshold_percent for row in sent_rows}

            new_thresholds = [t for t in reached_thresholds if t not in already_sent]
            if not new_thresholds:
                continue

            highest_new_threshold = max(new_thresholds)
            overspent = float(spent) - budget
            usage_percent = (float(spent) / budget) * 100

            message = (
                f"⚠️ <b>Byudjet ogohlantirishi ({highest_new_threshold}% chegara)!</b>\n\n"
                f"📅 Oy: <b>{current_year}-{current_month:02d}</b>\n"
                f"💰 Oylik byudjet: <b>{budget:,.0f}</b>\n"
                f"💸 Joriy xarajat: <b>{float(spent):,.0f}</b> ({usage_percent:.1f}%)\n"
                f"🔺 Limitdan oshdi: <b>{overspent:,.0f}</b>"
            )

            ok, err_reason = send_telegram_message(chat_id, message, user_id=user.id)
            if not ok:
                click.echo(
                    f"Xato ({format_ctx(user_id=user.id, chat_id=chat_id, error=err_reason)})",
                    err=True,
                )
                continue

            try:
                for t in new_thresholds:
                    db.session.add(
                        BudgetAlertLog(
                            user_id=user.id,
                            year=current_year,
                            month=current_month,
                            threshold_percent=t,
                        )
                    )
                db.session.commit()
                alerts_sent += 1
                logger.info(
                    "%s event=budget_alert_sent threshold=%s spent=%s budget=%s",
                    format_ctx(user_id=user.id, chat_id=chat_id),
                    highest_new_threshold,
                    float(spent),
                    budget,
                )
                click.echo(
                    f"Yuborildi: {format_ctx(user_id=user.id, chat_id=chat_id, chegara=f'{highest_new_threshold}%')}"
                )
            except IntegrityError as exc:
                db.session.rollback()
                reason = f"IntegrityError: {exc}"
                logger.warning(
                    "%s event=budget_alert_duplicate error=%r",
                    format_ctx(user_id=user.id, chat_id=chat_id),
                    reason,
                )
            except SQLAlchemyError as exc:
                db.session.rollback()
                reason = f"{type(exc).__name__}: {exc}"
                logger.error(
                    "%s event=budget_alert_log_failed error=%r",
                    format_ctx(user_id=user.id, chat_id=chat_id),
                    reason,
                )

        logger.info(
            "event=budget_alerts_finished period=%s-%02d alerts_sent=%s",
            current_year,
            current_month,
            alerts_sent,
        )
        click.echo(
            f"Tekshiruv yakunlandi ({current_year}-{current_month:02d}). "
            f"Yangi yuborilgan ogohlantirishlar: {alerts_sent}"
        )

```

---

### 3. `worker.py` loglash formati (`user_id`, `chat_id` va `error=...`)

Background Worker ichida xarajat saqlash, baza xatosi, Telegram javob yuborish xatosi va polling xatolari `user_id`, `chat_id` va `error=...` bilan yoziladi:

```python
import os
import re
import time
from decimal import Decimal, InvalidOperation
import requests
from sqlalchemy.exc import SQLAlchemyError

from app import create_app, db
from app.logging_utils import format_ctx, get_logger
from app.models import Expense, User

app = create_app()
logger = get_logger("moneylog.worker")


def parse_expense_text(text: str) -> tuple[Decimal | None, str]:
    match = re.search(r"(\d+(?:[.,]\d+)?)", text.replace(" ", ""))
    if not match:
        return None, text.strip()

    raw_num = match.group(1).replace(",", ".")
    try:
        amount = Decimal(raw_num)
    except InvalidOperation:
        return None, text.strip()

    if amount <= 0:
        return None, text.strip()

    note = text.replace(match.group(0), "", 1).strip() or "Xarajat"
    return amount, note


def get_or_create_telegram_user(chat_id: int, username: str | None) -> User:
    chat_id_str = str(chat_id)
    user = User.query.filter_by(telegram_chat_id=chat_id_str).first()
    if not user:
        safe_name = username or f"tg_{chat_id_str}"
        user = User(
            username=safe_name,
            telegram_chat_id=chat_id_str,
            oylik_byudjet=0,
        )
        db.session.add(user)
        db.session.commit()
        logger.info(
            "%s event=tg_user_created username=%r",
            format_ctx(user_id=user.id, chat_id=chat_id_str),
            safe_name,
        )
    return user


def send_reply(
    bot_token: str,
    chat_id: int | str,
    text: str,
    user_id: int | str | None = None,
) -> None:
    try:
        resp = requests.post(
            f"https://api.telegram.org/bot{bot_token}/sendMessage",
            json={"chat_id": chat_id, "text": text},
            timeout=10,
        )
        resp.raise_for_status()
    except requests.RequestException as exc:
        reason = f"{type(exc).__name__}: {exc}"
        logger.error(
            "%s event=tg_reply_failed error=%r",
            format_ctx(user_id=user_id, chat_id=chat_id),
            reason,
        )


def handle_message(message: dict) -> None:
    chat = message.get("chat", {})
    chat_id = chat.get("id")
    text = (message.get("text") or "").strip()
    if not chat_id or not text:
        return

    bot_token = os.getenv("TELEGRAM_BOT_TOKEN")
    if not bot_token:
        logger.error(
            "%s event=bot_token_missing error=%r",
            format_ctx(user_id=None, chat_id=chat_id),
            "TELEGRAM_BOT_TOKEN o'rnatilmagan",
        )
        return

    with app.app_context():
        try:
            user = get_or_create_telegram_user(chat_id, chat.get("username"))
        except SQLAlchemyError as exc:
            db.session.rollback()
            reason = f"{type(exc).__name__}: {exc}"
            logger.error(
                "%s event=db_user_lookup_failed error=%r",
                format_ctx(user_id=None, chat_id=chat_id),
                reason,
            )
            return

        if text == "/start":
            reply = (
                "MoneyLog botiga xush kelibsiz!\n"
                "Xarajat qo'shish uchun matn yuboring, masalan:\n"
                "tushlik 35000"
            )
            send_reply(bot_token, chat_id, reply, user_id=user.id)
            return

        amount, note = parse_expense_text(text)
        if amount is None:
            reason = f"Summa ajratilmadi: {text!r}"
            logger.warning(
                "%s event=expense_parse_failed error=%r",
                format_ctx(user_id=user.id, chat_id=chat_id),
                reason,
            )
            send_reply(
                bot_token,
                chat_id,
                "Summani aniqlab bo'lmadi. Masalan: tushlik 35000 deb yozing.",
                user_id=user.id,
            )
            return

        try:
            expense = Expense(
                user_id=user.id,
                amount=amount,
                category=note,
            )
            db.session.add(expense)
            db.session.commit()
            logger.info(
                "%s event=expense_saved amount=%s category=%r",
                format_ctx(user_id=user.id, chat_id=chat_id),
                amount,
                note,
            )
            send_reply(
                bot_token,
                chat_id,
                f"Saqlandi: {note} — {amount:,.0f}",
                user_id=user.id,
            )
        except SQLAlchemyError as exc:
            db.session.rollback()
            reason = f"{type(exc).__name__}: {exc}"
            logger.error(
                "%s event=expense_save_failed error=%r",
                format_ctx(user_id=user.id, chat_id=chat_id),
                reason,
            )
            send_reply(
                bot_token,
                chat_id,
                "Xarajatni saqlashda vaqtinchalik xatolik yuz berdi.",
                user_id=user.id,
            )


def run_worker() -> None:
    bot_token = os.getenv("TELEGRAM_BOT_TOKEN")
    if not bot_token:
        reason = "TELEGRAM_BOT_TOKEN o'rnatilmagan"
        logger.critical(
            "%s event=worker_startup_failed error=%r",
            format_ctx(user_id=None, chat_id=None),
            reason,
        )
        raise RuntimeError(reason)

    offset = None
    api_url = f"https://api.telegram.org/bot{bot_token}/getUpdates"
    logger.info("%s event=worker_started", format_ctx(user_id=None, chat_id=None))

    while True:
        params = {"timeout": 30}
        if offset is not None:
            params["offset"] = offset

        try:
            resp = requests.get(api_url, params=params, timeout=40)
            resp.raise_for_status()
            data = resp.json()
        except Exception as exc:
            reason = f"{type(exc).__name__}: {exc}"
            logger.error(
                "%s event=get_updates_failed error=%r",
                format_ctx(user_id=None, chat_id=None),
                reason,
            )
            time.sleep(5)
            continue

        for update in data.get("result", []):
            offset = update["update_id"] + 1
            if "message" in update:
                handle_message(update["message"])


if __name__ == "__main__":
    run_worker()

```

---

### Log qatori namunalari

```text
2026-12-22 10:20:01 | INFO | moneylog.worker | user_id=3 chat_id=551234567 event=expense_saved amount=35000 category='tushlik'
2026-12-22 10:21:14 | ERROR | moneylog.commands | user_id=3 chat_id=551234567 event=telegram_send_failed error='HTTPError: 403 Client Error: Forbidden for url: ...'
2026-12-22 10:22:00 | ERROR | moneylog.worker | user_id=- chat_id=551234567 event=db_user_lookup_failed error='OperationalError: connection refused'

```

Har bir xato va hodisa qatorida `user_id=...`, `chat_id=...` va `error=...` bir xil o‘rinda turadi — bu production loglarida aniq foydalanuvchi yoki chat bo‘yicha tez qidirish imkonini beradi.
**MoneyLog** loyihasini nol-dan production muhitga chiqarish va yakuniy sinovdan o‘tkazish uchun qisqa nazorat ro‘yxati quyida keltirilgan.

---

### 1. Tayyorlov va kod tekshiruvi

* **Mutlaq yo‘llar:** `static/` va `templates/` yo‘llari `os.path.dirname(os.path.abspath(__file__))` asosida qurilganini tekshiring.
* **Baza URL normalizatsiyasi:** `DATABASE_URL` (`postgres://` → `postgresql://`) to‘g‘ri o‘qilishini va bo‘sh bo‘lsa aniq xato chiqarishini tekshiring.
* **Maxfiy ma’lumotlar:** `SECRET_KEY`, `DATABASE_URL` va `TELEGRAM_BOT_TOKEN` kodga yozilmasdan muhit o‘zgaruvchilari (`Env Vars`) orqali berilganini tasdiqlang.
* **Testlar:** `pytest` orqali `user_id` filtri, `None` qiymatlar, shaxsiy `alert_thresholds`, takroriy xabar yubormaslik va auth/owner ruxsatlari o‘tganini tekshiring.

---

### 2. Hosting servislarini sozlash (Web + Worker + PostgreSQL)

* **PostgreSQL bazasi:** Production PostgreSQL bazasini yarating va ulanish satrini (`DATABASE_URL`) tayyorlang.
* **Web Service (Flask):** `gunicorn` bilan ishga tushiring, build bosqichida `pip install -r requirements.txt && flask db upgrade` bajarilishini belgilang.
* **Background Worker (Telegram Bot):** Alohida worker servis sifatida `python worker.py` bilan ishga tushiring (Web Service emas) va Web Service bilan **bir xil** `DATABASE_URL` hamda `TELEGRAM_BOT_TOKEN` ga ulang.

---

### 3. Yakuniy sinov (Smoke & End-to-End Check)

* **Veb-sayt va statik fayllar:** Bosh sahifa `200 OK` qaytarishini, CSS va JS fayllar `404` xatosiz yuklanishini tekshiring.
* **Xavfsizlik va sozlamalar:** Autentifikatsiyasiz so‘rovga `401`, boshqa foydalanuvchi profiliga `403`, o‘z `oylik_byudjet` va `alert_thresholds` sozlamalariga `200` qaytishini sinang.
* **Veb + Telegram oqimi:** Veb-saytdan va Telegram botdan (`tushlik 25000`) xarajat qo‘shib, ikkalasi ham bitta PostgreSQL bazasiga yozilishini tasdiqlang.
* **CLI ogohlantirish:** `flask send-budget-alerts` ni ishga tushirib, limitdan oshgan foydalanuvchiga xabar kelishini va ketma-ket ikkinchi chaqiruvda bir xil chegarada takroriy xabar yuborilmasligini tekshiring.
* **Loglar va `README.md`:** Worker va Web loglarida `user_id`, `chat_id` va `error=...` ko‘rinishini tekshiring; `README.md` ni jonli havola, GitHub repo manzili va tekshiruv ro‘yxati bilan yangilang.
