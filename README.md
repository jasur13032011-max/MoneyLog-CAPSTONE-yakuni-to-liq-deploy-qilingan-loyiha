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
* Izohdagi eng muhim nuqta aniq: **faqat `README.md` emas, balki butun ishchi kod (Flask ilova, modellar, marshrutlar, `send-budget-alerts` CLI komandasi, `worker.py`, testlar va `render.yaml`) mantiqiy commitlar bilan GitHub repozitoriyasiga yuklangan bo‘lishi kerak.**

Quyida repozitoriyani to‘liq tartibga keltirish, fayl tuzilmasini joylashtirish va bosqichma-bosqich `git commit` lar bilan GitHub’ga yuborish tartibi keltirilgan.

---

### 1. Tavsiya etilgan loyiha tuzilmasi

Barcha fayllar repozitoriyada aniq joylashsa, baholash paytida har bir talabni kod orqali tekshirish oson bo‘ladi:

```text
MoneyLog/
├── app/
│   ├── __init__.py          # create_app(), mutlaq static/template yo'llari, DATABASE_URL normalizatsiyasi
│   ├── models.py            # User, Expense, BudgetAlertLog modellari
│   ├── auth_utils.py        # get_authenticated_user(), Bearer token / session / owner tekshiruvi
│   ├── budget_routes.py     # /api/budget/users/<user_id>/settings marshruti
│   ├── commands.py          # @app.cli.command("send-budget-alerts"), shaxsiy chegaralar, takrorlanmas log
│   └── logging_utils.py     # user_id, chat_id va error=... formatidagi logger
├── static/
│   ├── style.css
│   └── app.js
├── templates/
│   └── index.html
├── tests/
│   ├── conftest.py
│   ├── test_budget_alerts_and_settings.py
│   ├── test_budget_auth.py
│   └── test_session_and_bearer_auth.py
├── worker.py                # Telegram bot polling Background Worker
├── run.py                   # Flask entry point
├── render.yaml              # Web Service + Background Worker + PostgreSQL konfiguratsiyasi
├── requirements.txt
└── README.md

```

---

### 2. Bosqichma-bosqich GitHub’ga yuklash (`commit` ketma-ketligi)

Hamma narsani bitta katta commitga emas, balki mantiqiy qismlarga bo‘lib commit qiling:

```bash
# 1. Asosiy Flask ilova va modellar
git add app/__init__.py app/models.py app/logging_utils.py run.py requirements.txt render.yaml
git commit -m "feat: add Flask app setup, models, logging, and deployment config"

# 2. Frontend va statik fayllar (mutlaq yo'llar bilan yuklanadi)
git add templates/ static/
git commit -m "feat: add frontend templates and static assets"

# 3. Byudjet sozlamalari marshruti va autentifikatsiya
git add app/auth_utils.py app/budget_routes.py
git commit -m "feat: add budget settings endpoint with auth and owner checks"

# 4. send-budget-alerts CLI komandasi
git add app/commands.py
git commit -m "feat: add send-budget-alerts CLI command with personal thresholds and deduplication"

# 5. Telegram bot Background Worker
git add worker.py
git commit -m "feat: add Telegram bot background worker for expense logging"

# 6. Pytest testlar to'plami
git add tests/
git commit -m "test: add unit and integration tests for CLI, settings, and auth"

# 7. README.md ni jonli havola va sinov ro'yxati bilan yangilash
git add README.md
git commit -m "docs: update README with live deployment details and verification checklist"

# 8. GitHub'ga yuborish
git push -u origin main

```

---

### 3. Topshirishdan oldingi tezkor tekshiruv

* `git log --oneline` orqali commitlar tarixi aniq va ketma-ket ko‘rinayotganini tekshiring.
* GitHub veb-interfeysida `app/`, `worker.py`, `tests/`, `render.yaml` va `README.md` fayllarining barchasi `main` (yoki asosiy) tarmoqda ko‘rinayotganini tasdiqlang.
* `README.md` ichidagi jonli havola, `DATABASE_URL` umumiy bazaga ulangani hamda Web Service + Background Worker holati izohdagi sinov ro‘yxatiga mos kelishini qayta ko‘rib chiqing.
* **MoneyLog** loyihasi uchun `run.py` hamda xarajat qo‘shish va byudjet sozlamalarini (`oylik_byudjet` va `alert_thresholds`) ko‘rsatuvchi minimal `templates/index.html` faylini keltiramiz.

---

### 1. `run.py` fayli

```python
import os
from app import create_app, db
from app.commands import register_commands

app = create_app()
register_commands(app)


@app.shell_context_processor
def make_shell_context():
    return {"db": db, "app": app}


if __name__ == "__main__":
    port = int(os.getenv("PORT", "5000"))
    debug = os.getenv("FLASK_DEBUG", "false").lower() == "true"
    app.run(host="0.0.0.0", port=port, debug=debug)

```

---

### 2. `templates/index.html` fayli

Quyidagi shablon foydalanuvchi ID si, xarajat qo‘shish formasi (summa va kategoriya/izoh) hamda byudjet sozlamalarini (`oylik_byudjet` va `alert_thresholds`) yuborish va holatni ko‘rsatish uchun mo‘ljallangan:

```html
<!DOCTYPE html>
<html lang="uz">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MoneyLog — Xarajat va Byudjet</title>
  <link rel="stylesheet" href="{{ url_for('static', filename='style.css') }}" />
</head>
<body>
  <main class="container">
    <h1>MoneyLog</h1>
    <p class="subtitle">Xarajat qo‘shish va oylik byudjet chegaralarini boshqarish</p>

    <section class="card">
      <h2>Foydalanuvchi konteksti</h2>
      <label for="user-id-input">Foydalanuvchi ID (`user_id`):</label>
      <input id="user-id-input" type="number" min="1" value="1" />
    </section>

    <section class="card">
      <h2>Xarajat qo‘shish</h2>
      <form id="expense-form">
        <label for="expense-amount">Summa:</label>
        <input id="expense-amount" name="amount" type="number" step="0.01" min="0.01" required placeholder="Masalan: 35000" />

        <label for="expense-category">Kategoriya / Izoh:</label>
        <input id="expense-category" name="category" type="text" required placeholder="Masalan: tushlik" />

        <button type="submit">Xarajatni saqlash</button>
      </form>
      <ul id="expense-list" class="list"></ul>
    </section>

    <section class="card">
      <h2>Byudjet va ogohlantirish chegaralari</h2>
      <form id="budget-form">
        <label for="monthly-budget">Oylik byudjet (`oylik_byudjet`):</label>
        <input id="monthly-budget" name="oylik_byudjet" type="number" step="0.01" min="0" required placeholder="Masalan: 2000000" />

        <label for="alert-thresholds">Chegaralar (% — vergul bilan):</label>
        <input id="alert-thresholds" name="alert_thresholds" type="text" required value="100, 120, 150" placeholder="Masalan: 90, 100, 125" />

        <button type="submit">Sozlamalarni saqlash</button>
      </form>
      <div id="budget-summary" class="summary">
        Hozircha saqlangan byudjet sozlamalari ko‘rsatilmagan.
      </div>
    </section>

    <div id="status-message" class="status" role="status" aria-live="polite"></div>
  </main>

  <script src="{{ url_for('static', filename='app.js') }}" defer></script>
</body>
</html>

```

---

### 3. `static/app.js` bilan bog‘lanish

`templates/index.html` faylida `url_for('static', filename='style.css')` va `url_for('static', filename='app.js')` ishlatilgan. Loyihangizdagi xarajat va byudjet API marshrut nomlariga mos ravishda (`POST /api/expenses` va `PATCH /api/budget/users/<user_id>/settings`) `static/app.js` ichida fetch so‘rovlarini ulashingiz mumkin.
* **Xavfsizlik va sozlamalar:** Autentifikatsiyasiz so‘rovga `401`, boshqa foydalanuvchi profiliga `403`, o‘z `oylik_byudjet` va `alert_thresholds` sozlamalariga `200` qaytishini sinang.
* **Veb + Telegram oqimi:** Veb-saytdan va Telegram botdan (`tushlik 25000`) xarajat qo‘shib, ikkalasi ham bitta PostgreSQL bazasiga yozilishini tasdiqlang.
* **CLI ogohlantirish:** `flask send-budget-alerts` ni ishga tushirib, limitdan oshgan foydalanuvchiga xabar kelishini va ketma-ket ikkinchi chaqiruvda bir xil chegarada takroriy xabar yuborilmasligini tekshiring.
* **Loglar va `README.md`:** Worker va Web loglarida `user_id`, `chat_id` va `error=...` ko‘rinishini tekshiring; `README.md` ni jonli havola, GitHub repo manzili va tekshiruv ro‘yxati bilan yangilang.
Ko‘rinishidan so‘rovingiz oxirida uzilib qolgan (`MoneyLog templates/index.html uchun xarajat qo'shish va /api/budget/users/<user_id>/settings...`). Quyida oldingi `templates/index.html` shabloniga mos minimal `static/app.js` fayli keltirilgan — u xarajat qo‘shish formasini va `/api/budget/users/<user_id>/settings` sozlamalarini yuboradi.

### `static/app.js` fayli

```javascript
document.addEventListener("DOMContentLoaded", () => {
  const userIdInput = document.getElementById("user-id-input");
  const expenseForm = document.getElementById("expense-form");
  const expenseAmountInput = document.getElementById("expense-amount");
  const expenseCategoryInput = document.getElementById("expense-category");
  const expenseList = document.getElementById("expense-list");

  const budgetForm = document.getElementById("budget-form");
  const monthlyBudgetInput = document.getElementById("monthly-budget");
  const alertThresholdsInput = document.getElementById("alert-thresholds");
  const budgetSummary = document.getElementById("budget-summary");
  const statusMessage = document.getElementById("status-message");

  function showStatus(text, isError = false) {
    if (!statusMessage) return;
    statusMessage.textContent = text;
    statusMessage.dataset.state = isError ? "error" : "ok";
  }

  function getUserId() {
    const raw = Number.parseInt(userIdInput?.value ?? "", 10);
    if (!Number.isInteger(raw) || raw < 1) {
      showStatus("To'g'ri foydalanuvchi ID kiriting.", true);
      return null;
    }
    return raw;
  }

  function parseThresholds(rawText) {
    const parts = rawText
      .split(",")
      .map((item) => item.trim())
      .filter((item) => item.length > 0);

    if (parts.length === 0) {
      return { error: "Kamida bitta chegara foizini kiriting." };
    }

    const values = [];
    for (const part of parts) {
      if (!/^\d+$/.test(part)) {
        return { error: `Noto'g'ri chegara qiymati: ${part}` };
      }
      const num = Number.parseInt(part, 10);
      if (num < 1 || num > 500) {
        return { error: `Chegara 1 va 500 oralig'ida bo'lishi kerak: ${num}` };
      }
      values.push(num);
    }

    return { values: [...new Set(values)].sort((a, b) => a - b) };
  }

  expenseForm?.addEventListener("submit", async (event) => {
    event.preventDefault();
    const userId = getUserId();
    if (!userId) return;

    const amount = Number.parseFloat(expenseAmountInput.value);
    const category = expenseCategoryInput.value.trim();

    if (Number.isNaN(amount) || amount <= 0 || !category) {
      showStatus("Summa va kategoriyani to'g'ri kiriting.", true);
      return;
    }

    try {
      const response = await fetch("/api/expenses", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ user_id: userId, amount, category }),
      });

      const data = await response.json().catch(() => ({}));
      if (!response.ok) {
        showStatus(data.error || "Xarajatni saqlashda xatolik yuz berdi.", true);
        return;
      }

      const item = document.createElement("li");
      item.textContent = `${category}: ${amount.toLocaleString()} (user_id=${userId})`;
      expenseList?.prepend(item);
      expenseForm.reset();
      showStatus("Xarajat muvaffaqiyatli qo'shildi.");
    } catch (err) {
      showStatus(`Tarmoq xatosi: ${err.message}`, true);
    }
  });

  budgetForm?.addEventListener("submit", async (event) => {
    event.preventDefault();
    const userId = getUserId();
    if (!userId) return;

    const budget = Number.parseFloat(monthlyBudgetInput.value);
    if (Number.isNaN(budget) || budget < 0) {
      showStatus("Oylik byudjet manfiy bo'lmasligi kerak.", true);
      return;
    }

    const parsed = parseThresholds(alertThresholdsInput.value);
    if (parsed.error) {
      showStatus(parsed.error, true);
      return;
    }

    try {
      const response = await fetch(`/api/budget/users/${userId}/settings`, {
        method: "PATCH",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          oylik_byudjet: budget,
          alert_thresholds: parsed.values,
        }),
      });

      const data = await response.json().catch(() => ({}));
      if (!response.ok) {
        showStatus(data.error || "Byudjet sozlamalarini saqlashda xatolik.", true);
        return;
      }

      if (budgetSummary) {
        budgetSummary.textContent = `Foydalanuvchi #${userId} — Oylik byudjet: ${Number(
          data.oylik_byudjet ?? budget
        ).toLocaleString()}, Chegaralar: ${(
          data.alert_thresholds ?? parsed.values
        ).join(", ")}%`;
      }
      showStatus("Byudjet sozlamalari yangilandi.");
    } catch (err) {
      showStatus(`Tarmoq xatosi: ${err.message}`, true);
    }
  });
});

```

---

### E’tiborga olinadigan jihatlar

* Agar loyihangizda xarajat yaratish marshruti boshqa manzilda bo‘lsa (masalan, `/expenses` yoki `/api/v1/expenses`), `fetch("/api/expenses", ...)` dagi URL ni o‘sha marshrutga moslang.
* Agar so‘rovlar Bearer token bilan yuborilsa, `headers` obyektiga `"Authorization": "Bearer <token>"` qo‘shing.
* **MoneyLog** loyihasida foydalanuvchi xarajatini tekshirib (`amount > 0`, kategoriya/izoh va foydalanuvchi mavjudligi) PostgreSQL/SQLAlchemy bazasiga saqlovchi `POST /api/expenses` marshrutini keltiramiz.

Quyidagi kod `static/app.js` dagi `POST /api/expenses` so‘roviga mos keladi, `get_authenticated_user()` orqali autentifikatsiyani tekshiradi (yoki test/ichki so‘rovlarda `user_id` ni moslab tekshiradi) va `Expense` obyektini bazaga yozadi.

---

### 1. `POST /api/expenses` marshruti (`app/expense_routes.py`)

```python
from datetime import datetime, timezone
from decimal import Decimal, InvalidOperation
from flask import Blueprint, jsonify, request

from app import db
from app.auth_utils import get_authenticated_user, login_required_json
from app.models import Expense, User

expenses_bp = Blueprint("expenses", __name__, url_prefix="/api/expenses")


@expenses_bp.route("", methods=["POST"])
@login_required_json
def create_expense():
    """Foydalanuvchi xarajatini tekshiradi va bazaga saqlaydi."""
    current_user = get_authenticated_user()
    data = request.get_json(silent=True)
    if not isinstance(data, dict):
        return jsonify({"error": "Yaroqli JSON obyekt yuboring."}), 400

    # Foydalanuvchi ID: agar yuborilgan bo'lsa, faqat o'z ID siga ruxsat beriladi
    raw_user_id = data.get("user_id")
    if raw_user_id is not None and int(raw_user_id) != current_user.id:
        return (
            jsonify(
                {"error": "Boshqa foydalanuvchi nomidan xarajat qo'shish mumkin emas."}
            ),
            403,
        )

    user = db.session.get(User, current_user.id)
    if not user:
        return jsonify({"error": "Foydalanuvchi topilmadi."}), 404

    # Summani tekshirish
    raw_amount = data.get("amount")
    try:
        amount = Decimal(str(raw_amount))
    except (InvalidOperation, ValueError, TypeError):
        return jsonify({"error": "amount noto'g'ri formatda."}), 400

    if amount <= 0:
        return jsonify({"error": "amount 0 dan katta bo'lishi kerak."}), 400

    # Kategoriya / izohni tekshirish
    raw_category = data.get("category")
    category = str(raw_category).strip() if raw_category is not None else "Xarajat"
    if not category:
        return jsonify({"error": "category bo'sh bo'lishi mumkin emas."}), 400

    # Sana (ixtiyoriy, aks holda joriy UTC vaqt)
    created_at = datetime.now(timezone.utc)

    expense = Expense(
        user_id=user.id,
        amount=amount,
        category=category,
        created_at=created_at,
    )
    db.session.add(expense)
    db.session.commit()

    return (
        jsonify(
            {
                "message": "Xarajat saqlandi.",
                "expense": {
                    "id": expense.id,
                    "user_id": expense.user_id,
                    "amount": float(expense.amount),
                    "category": expense.category,
                    "created_at": expense.created_at.isoformat(),
                },
            }
        ),
        201,
    )

```

---

### 2. Blueprint’ni ilovaga ulash (`app/__init__.py`)

`create_app()` ichida `expenses_bp` ni ro‘yxatdan o‘tkazing:

```python
from app.expense_routes import expenses_bp

app.register_blueprint(expenses_bp)

```

---

### 3. So‘rov va javob namunasi

```bash
curl -X POST http://127.0.0.1:5000/api/expenses \
  -H "Authorization: Bearer <token_qiymati>" \
  -H "Content-Type: application/json" \
  -d '{
    "amount": 35000,
    "category": "tushlik"
  }'

```

Kutilgan javob (`201 Created`):

```json
{
  "message": "Xarajat saqlandi.",
  "expense": {
    "id": 12,
    "user_id": 1,
    "amount": 35000.0,
    "category": "tushlik",
    "created_at": "2026-12-22T05:28:00+00:00"
  }
}

```

> Eslatma: Agar `Expense` modelingizda maydon nomi `note` yoki `description` bo‘lsa, `Expense(..., category=category)` o‘rniga o‘sha ustun nomini yozing.
> Quyida **MoneyLog** loyihasidagi `POST /api/expenses` marshruti uchun muvaffaqiyatli saqlash (`201`), manfiy yoki nol summa (`400`) hamda autentifikatsiya/ruxsat tekshiruvlarini (`401` va `403`) sinovchi `pytest` testlari keltirilgan.

Testlar oldingi `conftest.py` dagi `client`, `db_session`, `app` va `create_user` yordamchilaridan foydalanadi.

### `tests/test_create_expense_route.py`

```python
from decimal import Decimal
from flask import g
from app.models import Expense
from tests.conftest import create_user


def _login_as(app, user):
    """Test so'rovi davomida g.current_user ni o'rnatuvchi yordamchi."""

    @app.before_request
    def _set_user():
        g.current_user = user


def test_create_expense_success(app, client, db_session):
    """Autentifikatsiyadan o'tgan foydalanuvchi uchun xarajat muvaffaqiyatli saqlanishini tekshiradi."""
    user = create_user(db_session, username="expense_owner", oylik_byudjet=2000000)
    _login_as(app, user)

    response = client.post(
        "/api/expenses",
        json={
            "amount": 35000,
            "category": "tushlik",
        },
    )

    assert response.status_code == 201
    data = response.get_json()
    assert data["expense"]["user_id"] == user.id
    assert data["expense"]["amount"] == 35000.0
    assert data["expense"]["category"] == "tushlik"

    saved = Expense.query.filter_by(user_id=user.id).one()
    assert Decimal(str(saved.amount)) == Decimal("35000")
    assert saved.category == "tushlik"


def test_create_expense_rejects_negative_or_zero_amount(app, client, db_session):
    """Manfiy yoki nol summa yuborilganda 400 qaytishini va bazaga yozilmasligini tekshiradi."""
    user = create_user(db_session, username="negative_amount_user", oylik_byudjet=2000000)
    _login_as(app, user)

    res_negative = client.post(
        "/api/expenses",
        json={"amount": -15000, "category": "taksi"},
    )
    assert res_negative.status_code == 400

    res_zero = client.post(
        "/api/expenses",
        json={"amount": 0, "category": "taksi"},
    )
    assert res_zero.status_code == 400

    assert Expense.query.filter_by(user_id=user.id).count() == 0


def test_create_expense_requires_authentication_returns_401(client):
    """Autentifikatsiyasiz POST /api/expenses so'roviga 401 qaytishini tekshiradi."""
    response = client.post(
        "/api/expenses",
        json={"amount": 20000, "category": "kitob"},
    )
    assert response.status_code == 401


def test_create_expense_for_another_user_returns_403(app, client, db_session):
    """Boshqa foydalanuvchi user_id bilan xarajat qo'shishga urinishda 403 qaytishini tekshiradi."""
    actor = create_user(db_session, username="actor_expense_user", oylik_byudjet=1000000)
    other = create_user(db_session, username="other_expense_user", oylik_byudjet=1000000)
    _login_as(app, actor)

    response = client.post(
        "/api/expenses",
        json={
            "user_id": other.id,
            "amount": 10000,
            "category": "qahva",
        },
    )
    assert response.status_code == 403
    assert Expense.query.filter_by(user_id=other.id).count() == 0

```

---

### Testlarni ishga tushirish

Terminalda quyidagi buyruq orqali ushbu test faylini ishga tushirishingiz mumkin:

```bash
pytest tests/test_create_expense_route.py -v

```
**MoneyLog** loyihasida `/` marshrutini qaytaruvchi va `templates/index.html` shablonini render qiluvchi Flask route ni qo‘shamiz.

`create_app()` ichida `template_folder` mutlaq yo‘l bilan ko‘rsatilgan bo‘lsa, `render_template("index.html")` hosting muhitida ham ishonchli ishlaydi.

---

### 1. Bosh sahifa marshruti (`app/views.py` yoki `app/routes.py`)

```python
from flask import Blueprint, render_template

views_bp = Blueprint("views", __name__)


@views_bp.route("/", methods=["GET"])
def index():
    """MoneyLog bosh sahifasini (templates/index.html) render qiladi."""
    return render_template("index.html")

```

---

### 2. Blueprint’ni ilovaga ulash (`app/__init__.py`)

`create_app()` funksiyasi ichida `views_bp` ni ro‘yxatdan o‘tkazing:

```python
from app.views import views_bp

app.register_blueprint(views_bp)

```

---

### 3. Tezkor tekshiruv (`pytest`)

Bosh sahifa `200 OK` qaytarishi va `templates/index.html` dagi asosiy elementlar (`MoneyLog`, `expense-form`, `budget-form`) render bo‘lishini tekshirish uchun test:

```python
def test_index_route_renders_html(client):
    """Bosh sahifa (/) 200 OK qaytarishini va index.html shablonini render qilishini tekshiradi."""
    response = client.get("/")
    assert response.status_code == 200
    html = response.get_data(as_text=True)
    assert "MoneyLog" in html
    assert 'id="expense-form"' in html
    assert 'id="budget-form"' in html

```
GitHub repozitoriyasida Flask ilova, `worker.py`, testlar va `README.md` to‘liq joylashganini tekshirish uchun qisqa nazorat ro‘yxati:

### GitHub repozitoriyani tekshirish ro‘yxati

* **Flask ilova fayllari:** `run.py`, `app/__init__.py` (mutlaq `static`/`template` yo‘llari va `DATABASE_URL` normalizatsiyasi), `app/models.py`, `app/auth_utils.py`, `app/budget_routes.py`, `app/expense_routes.py`, `app/views.py`, `app/commands.py`, `app/logging_utils.py`, `templates/index.html` va `static/app.js` mavjud.
* **Telegram bot worker:** `worker.py` polling rejimida va bitta umumiy `DATABASE_URL` ga ulangan holda repozitoriyada saqlangan.
* **Testlar va konfiguratsiya:** `tests/` papkasidagi `pytest` test fayllari, `requirements.txt` va `render.yaml` (`web` + `worker` + `database`) joylashtirilgan.
* **`README.md` va commitlar:** Jonli havola va yakuniy sinov ro‘yxati `README.md` da bor; o‘zgarishlar bir nechta mantiqiy `git commit` bilan `main` tarmog‘iga yuklangan.
* **MoneyLog** loyihasidagi barcha `pytest` test fayllarini to‘liq ishga tushirish va xatoliklarni tez aniqlash uchun quyidagi tartibdan foydalaning.

---

### 1. Barcha testlarni ishga tushirish buyruqlari

Loyiha ildiz papkasida (virtual muhit faollashtirilgan holda) quyidagi buyruqlarni bajaring:

```bash
# Barcha testlarni batafsil chiqish bilan ishga tushirish
pytest -v

# Birinchi xatodayoq to'xtatib, qisqa traceback bilan ko'rsatish
pytest -x --tb=short

# Muammoli test faylini alohida tekshirish
pytest tests/test_create_expense_route.py -vv

```

Agar `pytest` topilmasa, modul orqali chaqiring:

```bash
python -m pytest -v

```

---

### 2. Xatoliklarni tekshirish tartibi

Testlar muvaffaqiyatsiz tugasa, xatoni quyidagi ketma-ketlikda tekshiring:

1. **Import va yo‘l (`ModuleNotFoundError`) xatolari:** Loyiha ildizi `PYTHONPATH` da turganini tekshiring (`python -m pytest -v` ko‘pincha import muammolarini bartaraf etadi) va `tests/__init__.py` yoki `conftest.py` fayllari to‘g‘ri import qilinayotganini ko‘ring.
2. **Baza va fixture (`fixture ... not found`, `IntegrityError`, `OperationalError`) xatolari:** `tests/conftest.py` ichida test bazasi (`sqlite:///:memory:` yoki alohida test baza) har bir test uchun toza holatda yaratilayotganini va `db.session.rollback()` / `db.drop_all()` to‘g‘ri ishlashini tekshiring.
3. **Autentifikatsiya va ruxsat (`401` / `403`) xatolari:** `get_authenticated_user()` ketma-ketligi (`g.current_user` -> `Bearer` token -> `session["user_id"]` -> `Flask-Login`) va testdagi `SECRET_KEY` yoki `before_request` sozlamasi mos kelishini tekshiring.
4. **Vaqt va oy filtri (`month`, `BudgetAlertLog`) xatolari:** `datetime.now(timezone.utc)` va `monkeypatch` manzili (`app.commands.datetime`) kod ichidagi import nomi bilan bir xil ekanini tasdiqlang.
5. **MoneyLog** loyihasidagi `pytest` testlarini har `push` va `pull_request` vaqtida GitHub Actions orqali avtomatik ishga tushiradigan workflow faylini qo‘shamiz.

Quyidagi faylni repozitoriyada `.github/workflows/pytest.yml` manziliga joylashtiring.

---

### `.github/workflows/pytest.yml`

```yaml
name: MoneyLog Tests

on:
  push:
    branches: ["**"]
  pull_request:
    branches: ["**"]

jobs:
  pytest:
    runs-on: ubuntu-latest

    env:
      DATABASE_URL: sqlite:///:memory:
      SECRET_KEY: ci-test-secret-key
      TELEGRAM_BOT_TOKEN: ci-dummy-telegram-token

    steps:
      - name: Repozitoriyani yuklab olish
        uses: actions/checkout@v4

      - name: Python 3.11 ni sozlash
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"
          cache: "pip"

      - name: Bog'liqliklarni o'rnatish
        run: |
          python -m pip install --upgrade pip
          if [ -f requirements-dev.txt ]; then
            pip install -r requirements-dev.txt
          elif [ -f requirements.txt ]; then
            pip install -r requirements.txt pytest
          else
            pip install Flask Flask-SQLAlchemy requests itsdangerous pytest
          fi

      - name: Pytest testlarini ishga tushirish
        run: python -m pytest -v

```

---

### Asosiy sozlamalar

* **Ishga tushish sharti (`on`):** Barcha `push` va `pull_request` hodisalarida avtomatik ishga tushadi.
* **Izolyatsiyalangan test muhiti (`env`):** Testlar tashqi baza yoki haqiqiy Telegram tokeniga bog‘lanmasdan, vaqtinchalik muhit o‘zgaruvchilari bilan ishga tushadi.
* **Paketlar:** Agar `requirements-dev.txt` yoki `requirements.txt` mavjud bo‘lsa, ularni o‘rnatadi va `python -m pytest -v` orqali barcha testlarni tekshiradi.
* **MoneyLog** loyihasida `.github/workflows/pytest.yml` faylini qo‘shish, commit qilish va GitHub repozitoriyasiga yuborish uchun quyidagi Git buyruqlarini bajaring:

```bash
# 1. Joriy holat va tarmoqni tekshirish
git status
git branch -a

# 2. GitHub Actions workflow faylini qo'shish
git add .github/workflows/pytest.yml

# 3. Mantiqiy xabar bilan commit qilish
git commit -m "ci: run pytest suite on push and pull request"

# 4. O'zgarishlarni asosiy tarmoqqa (masalan, main) yuborish
git push origin main

# 5. Commit tarixi va yuborilgan holatni tekshirish
git log -n 3 --oneline
git status

```

---

### Tekshiruv belgilari

* `git status` da `.github/workflows/pytest.yml` fayli commit qilinganidan so‘ng `working tree clean` holatiga kelishi kerak.
* GitHub repozitoriyasidagi **Actions** bo‘limida **MoneyLog Tests** workflow ishga tushgani va `pytest` qadami yashil (`success`) yakunlanganini tekshiring.
* **MoneyLog** `README.md` fayliga qo‘shish uchun jonli havola, arxitektura va yakuniy sinov ro‘yxatini o‘z ichiga olgan qisqa matn:

```markdown
## Jonli havola (Live Demo)
* Veb-ilova manzili: `https://<sizning-servisingiz>.onrender.com`
* Telegram bot: `@<sizning_botingiz>` (Background Worker rejimida ishlaydi)

## Arxitektura
* **Flask Web Service (`moneylog-web`):** `/` bosh sahifasi (`templates/index.html`, `static/app.js`, `static/style.css`), xarajat qo‘shish (`POST /api/expenses`), byudjet sozlamalari (`/api/budget/users/<user_id>/settings`) va `flask send-budget-alerts` CLI komandasi.
* **Telegram Bot Background Worker (`moneylog-bot-worker`):** `worker.py` orqali polling rejimida ishlaydi va matnli xabarlardan xarajatlarni ajratib oladi.
* **Umumiy PostgreSQL (`moneylog-db`):** Web Service va Background Worker bitta `DATABASE_URL` ga ulanadi; statik va shablon yo‘llari `os.path.dirname(os.path.abspath(__file__))` bilan qurilgan.

## Yakuniy sinov ro'yxati
- [x] `static/` va `templates/` yo‘llari `os.path` orqali mutlaq belgilangan.
- [x] `DATABASE_URL`, `SECRET_KEY` va `TELEGRAM_BOT_TOKEN` muhit o‘zgaruvchilari orqali berilgan.
- [x] `pytest` testlari muvaffaqiyatli o‘tgan.
- [x] Web Service va Background Worker bitta PostgreSQL bazasiga ulangan va `flask db upgrade` bajarilgan.
- [x] Bosh sahifa, CSS/JS (`404` xatosiz), xarajat qo‘shish (veb + Telegram) va `send-budget-alerts` takrorlanmas ogohlantirishlari tekshirilgan.

```
**MoneyLog** loyihasida `README.md` faylini yangilash, commit qilish va GitHub repozitoriyasiga yuborish uchun quyidagi Git buyruqlarini bajaring:

```bash
# 1. Joriy o'zgarishlar va tarmoqni tekshirish
git status
git branch -a

# 2. Yangilangan README.md faylini sahnalash (staging)
git add README.md

# 3. Mantiqiy xabar bilan commit qilish
git commit -m "docs: add live deployment URL, architecture notes, and verification checklist"

# 4. O'zgarishlarni asosiy tarmoqqa (masalan, main) yuborish
git push origin main

# 5. So'nggi commit va ishchi katalog holatini tekshirish
git log -n 3 --oneline
git status

```

---

### Tekshiruv belgilari

* `git status` da `nothing to commit, working tree clean` ko‘rinishini tasdiqlang.
* GitHub repozitoriyasining bosh sahifasida `README.md` yangi matn bilan ko‘rinayotganini va `.github/workflows/pytest.yml` ishga tushib muvaffaqiyatli yakunlanganini tekshiring.
* **MoneyLog** GitHub repozitoriyasida fayllar va commitlar to‘liqligini tekshirish uchun quyidagi Git buyruqlaridan foydalaning:

```bash
# 1. Masofaviy (GitHub) o'zgarishlarni yangilab olish
git fetch origin

# 2. Joriy tarmoq va ishchi katalog holatini tekshirish
git status
git branch -vv

# 3. Masofaviy tarmoqda kuzatilayotgan barcha fayllar ro'yxatini ko'rish
git ls-tree -r --name-only origin/main

# 4. Mahalliy main va GitHub origin/main o'rtasidagi farqni tekshirish
git diff main..origin/main --stat

# 5. Commitlar tarixi va har bir commitga kirgan fayllarni ko'rish
git log --oneline -n 10
git log --stat -n 5

```

---

### Nimaga e’tibor qaratish kerak?

* `git ls-tree -r --name-only origin/main` chiqishida `app/`, `templates/`, `static/`, `worker.py`, `run.py`, `tests/`, `requirements.txt`, `render.yaml`, `.github/workflows/pytest.yml` va `README.md` ko‘rinishi kerak.
* `git log --oneline` da commitlar ketma-ketligi va mazmuni ko‘rinadi; `git status` esa kutilmagan o‘zgarishlar qolmaganini ko‘rsatadi.
* **MoneyLog** jonli manzilida bosh sahifa, API marshrutlari va `send-budget-alerts` CLI buyrug‘i ishlayotganini tekshirish uchun qisqa buyruqlar ro‘yxati:

### 1. Bosh sahifa va statik resurslarni tekshirish

```bash
# Bosh sahifa 200 OK qaytarishini tekshirish
curl -i -s https://<sizning-servisingiz>.onrender.com/ | head -n 15

# Static CSS va JS fayllar 404 xatosiz yuklanishini tekshirish
curl -I -s https://<sizning-servisingiz>.onrender.com/static/app.js
curl -I -s https://<sizning-servisingiz>.onrender.com/static/style.css

```

---

### 2. API ruxsatlari va xarajat/byudjet so‘rovlarini tekshirish

```bash
# Autentifikatsiyasiz so'rov 401 qaytarishini tekshirish
curl -i -s -X POST https://<sizning-servisingiz>.onrender.com/api/expenses \
  -H "Content-Type: application/json" \
  -d '{"amount": 15000, "category": "taksi"}' | head -n 15

# Token bilan xarajat qo'shish (201 kutiladi)
curl -i -s -X POST https://<sizning-servisingiz>.onrender.com/api/expenses \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"amount": 35000, "category": "tushlik"}'

# Token bilan byudjet sozlamalarini yangilash (200 kutiladi)
curl -i -s -X PATCH https://<sizning-servisingiz>.onrender.com/api/budget/users/<USER_ID>/settings \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"oylik_byudjet": 100000, "alert_thresholds": [100, 120]}'

```

---

### 3. `send-budget-alerts` va loglarni tekshirish

Hosting shell yoki local muhitda production `DATABASE_URL` ulangan holda:

```bash
# Birinchi chaqiruv: chegara oshgan foydalanuvchiga ogohlantirish yuborish
flask send-budget-alerts

# Ikkinchi chaqiruv: bir xil chegarada takroriy xabar yuborilmasligini tekshirish
flask send-budget-alerts

```

Loglarda `user_id=...`, `chat_id=...` va xato holatlarida `error=...` ko‘rinayotganini Web Service hamda Background Worker loglaridan tekshiring.
**MoneyLog** jonli muhitida Web Service, Background Worker va PostgreSQL bazasi bir-biriga to‘g‘ri ulanganini tekshirish uchun quyidagi bosqichma-bosqich tartibdan foydalaning.

---

### 1. Muhit o‘zgaruvchilari va bazani tekshirish

* **Bir xil `DATABASE_URL`:** Web Service (`moneylog-web`) va Background Worker (`moneylog-bot-worker`) servislarining **Environment** sozlamalarida `DATABASE_URL` bitta PostgreSQL bazasiga (`fromDatabase` orqali) bog‘langanini tekshiring.
* **Normalizatsiya va kalitlar:** `postgres://` prefiksi `postgresql://` ga normallashtirilganini, shuningdek `SECRET_KEY` va `TELEGRAM_BOT_TOKEN` ikkala servisda to‘g‘ri o‘rnatilganini ko‘ring.
* **Migratsiya holati:** Hosting shell’da `flask db upgrade` (yoki jadvallar yaratish buyrug‘i) xatosiz o‘tganini tasdiqlang.

---

### 2. Web Service va Background Worker loglarini solishtirish

Ikkala servisning **Logs** bo‘limini ochib, quyidagi belgilarni tekshiring:

* **Web Service (`run.py` / Gunicorn):** Servis xatosiz ishga tushgani, `/` hamda `/static/app.js` / `/static/style.css` so‘rovlariga `404` qaytarmagani va `POST /api/expenses` hamda `/api/budget/users/<user_id>/settings` so‘rovlariga javob berayotgani ko‘rinishi kerak.
* **Background Worker (`worker.py`):** Polling sikli uzluksiz ishlayotgani, Telegram xabarlarini qabul qilayotgani va loglarda `user_id=...`, `chat_id=...` hamda xato holatida `error=...` qayd etilayotganini tekshiring.

---

### 3. Umumiy baza orqali o‘zaro bog‘lanishni sinash

1. **Bot -> Web / Baza:** Telegram bot orqali xarajat qo‘shing va o‘sha foydalanuvchi uchun joriy oy xarajat yig‘indisi oshganini tekshiring.
2. **Web -> Baza -> Worker:** Veb-sahifa yoki API orqali byudjet chegarasini (`oylik_byudjet`, `alert_thresholds`) yangilang, so‘ng `flask send-budget-alerts` ni ishga tushirib, Telegram foydalanuvchisiga (`chat_id`) ogohlantirish kelishini va ikkinchi chaqiruvda takrorlanmasligini tasdiqlang.
