Airport API (Django)

REST API для керування авіаінфраструктурою, рейсами та бронюванням квитків.
Проєкт побудований на Django + Django REST Framework, використовує JWT-автентифікацію, PostgreSQL, Redis і Celery.

## Що тут відбувається

Система покриває базовий цикл авіаперевезень:

- довідники інфраструктури: країни, аеропорти, авіалінії, типи літаків, літаки;
- маршрути та рейси з розрахунком цін за класами місць;
- замовлення і квитки з перевіркою доступності місця;
- ролі користувачів (пасажир, менеджер аеропорту, менеджер авіалінії, системний адміністратор);
- асинхронна задача Celery, яка автоматично переводить `pending`-замовлення в `expired` через 15 хвилин.

## Технології

- Python 3.11
- Django 5.x
- Django REST Framework
- drf-spectacular (OpenAPI + Swagger)
- JWT (SimpleJWT)
- PostgreSQL
- Redis
- Celery
- Docker / Docker Compose

## Структура застосунків

- `users` — кастомний користувач (email як логін), ролі, профіль, реєстрація;
- `airports` — країни, аеропорти, авіалінії, типи літаків і флот;
- `flights` — маршрути та рейси, фільтрація/пошук/сортування, перевірки перетину рейсів;
- `orders` — замовлення і квитки, оплата/скасування/повернення;
- `core` — загальні permissions/filter backend;
- `config` — налаштування Django, URL-роутинг, Celery-конфіг.

## Ролі і доступ

- `customer`:
  - бачить заплановані рейси;
  - створює свої замовлення і квитки;
- `airport_admin`:
  - керує даними в межах свого аеропорту (через role-based фільтрацію);
- `airline_admin`:
  - керує літаком/типами літаків своєї авіалінії і бачить релевантні квитки;
- `system_admin`:
  - повний доступ до керування системою.

## Основні API-роути

Базовий префікс: `http://localhost:8000`

- Документація:
  - `GET /api/schema/` — OpenAPI schema
  - `GET /api/docs/` — Swagger UI
- Авторизація:
  - `POST /api/token/`
  - `POST /api/token/refresh/`
- Користувачі:
  - `/api/users/`
- Авіа-інфраструктура:
  - `/api/avia/countries/`
  - `/api/avia/airports/`
  - `/api/avia/airlines/`
  - `/api/avia/airplane-types/`
  - `/api/avia/airplanes/`
- Рейси:
  - `/api/routes/`
  - `/api/flights/`
- Замовлення і квитки:
  - `/api/orders/`
  - `/api/tickets/`

## Ключова бізнес-логіка

- Ціна квитка рахується на основі `base_price` рейсу та коефіцієнтів класу:
  - first class: `base_price * coef_first_class`
  - business class: `base_price * coef_business_class`
  - economy: `base_price`
- На один рейс не можна забронювати одне й те саме активне місце двічі.
- При створенні замовлення запускається Celery-задача на авто-протермінування через 900 секунд.
- Для `order` доступні custom actions:
  - `POST /api/orders/{id}/pay/`
  - `POST /api/orders/{id}/cancel/`
  - `POST /api/orders/{id}/refund/`

## Швидкий старт (Docker)

### 1) Створи `.env` у корені проєкту

Мінімально потрібні змінні:

```env
SECRET_KEY=your-secret-key
POSTGRES_DB=airport_db
POSTGRES_USER=airport_user
POSTGRES_PASSWORD=airport_password
POSTGRES_HOST=db
POSTGRES_PORT=5432
```

### 2) Підніми сервіси

```bash
docker compose up --build
```

Після запуску:
- API: `http://localhost:8000`
- Swagger: `http://localhost:8000/api/docs/`

### 3) Застосуй міграції і створи адміністратора

В окремому терміналі:

```bash
docker compose exec backend python manage.py migrate
docker compose exec backend python manage.py createsuperuser
```

## Запуск без Docker

```bash
python -m venv .venv
# Linux/macOS
source .venv/bin/activate
# Windows
.venv\Scripts\activate

pip install -r requirements.txt
```

Потрібно мати локально PostgreSQL і Redis та налаштований `.env`:

```env
SECRET_KEY=your-secret-key
POSTGRES_DB=airport_db
POSTGRES_USER=airport_user
POSTGRES_PASSWORD=airport_password
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
```

Потім:

```bash
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Окремо запусти Celery worker:

```bash
celery -A config worker -l INFO
```

## Корисні команди

```bash
python manage.py test
python manage.py makemigrations
python manage.py migrate
```
