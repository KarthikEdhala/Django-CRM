# DCRM — Django Customer Relationship Manager

A lightweight CRM application built with Django and PostgreSQL for managing customer records. It features secure user authentication, full CRUD operations on customer data, and a clean Bootstrap-powered interface.

---

## Features

- **User Authentication** — Register, log in, and log out with Django's built-in auth system
- **Customer Records** — Create, view, update, and delete customer records
- **Admin Panel** — Full Django admin interface for superuser management
- **Responsive UI** — Mobile-friendly design using Bootstrap 5

---

## Tech Stack

| Layer      | Technology             |
|------------|------------------------|
| Framework  | Django 6.0             |
| Language   | Python 3               |
| Database   | PostgreSQL             |
| Frontend   | Django Templates + Bootstrap 5 |
| Auth       | Django built-in authentication |

---

## Prerequisites

Make sure the following are installed on your machine:

- **Python 3.10+**
- **PostgreSQL** (running locally or accessible remotely)
- **pip** (Python package manager)
- **Git** (optional, for cloning)

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/dcrm.git
cd dcrm
```

### 2. Create and activate a virtual environment

```bash
python -m venv venv
source venv/bin/activate        # macOS / Linux
venv\Scripts\activate           # Windows
```

### 3. Install dependencies

```bash
pip install django psycopg2-binary
```

### 4. Set up the PostgreSQL database

Open a PostgreSQL shell (`psql`) and run:

```sql
CREATE DATABASE elderco;
```

Then update the database credentials in `dcrm/settings.py` if your PostgreSQL user or password differs from the defaults:

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'elderco',
        'USER': 'postgres',
        'PASSWORD': 'postgres',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
```

### 5. Apply migrations

```bash
python manage.py migrate
```

### 6. Create a superuser (optional, for admin access)

```bash
python manage.py createsuperuser
```

### 7. Run the development server

```bash
python manage.py runserver
```

Open your browser and navigate to **http://127.0.0.1:8000/**.

---

## Usage

### Register a new account

1. Go to the home page and click **Register**.
2. Fill in your details (username, name, email, password) and submit.
3. You will be logged in automatically after registration.

### Log in

1. Visit the home page at `/`.
2. Enter your username and password and click **Log In**.

### Manage customer records

Once logged in, the home page displays all existing customer records.

| Action | How |
|--------|-----|
| **View** a record  | Click on any record in the table to see full details |
| **Add** a record   | Click the **Add Record** button and fill in the form |
| **Update** a record | Open a record and click **Update** to edit its fields |
| **Delete** a record | Open a record and click **Delete** to remove it |

### Access the admin panel

Navigate to **http://127.0.0.1:8000/admin/** and log in with your superuser credentials to manage users and records directly.

---

## Project Structure

```
dcrm/
├── dcrm/                     # Django project configuration
│   ├── settings.py           # Settings (database, apps, middleware)
│   ├── urls.py               # Root URL configuration
│   ├── wsgi.py               # WSGI entry point
│   └── asgi.py               # ASGI entry point
├── website/                  # Main application
│   ├── migrations/           # Database migration files
│   ├── templates/            # HTML templates
│   │   ├── base.html         # Base layout with navbar
│   │   ├── home.html         # Home page (login + record list)
│   │   ├── register.html     # User registration form
│   │   ├── record.html       # Individual record detail view
│   │   ├── add_record.html   # Add new record form
│   │   └── update_record.html# Update existing record form
│   ├── models.py             # Record model definition
│   ├── views.py              # View functions (CRUD + auth)
│   ├── forms.py              # SignUpForm and AddRecordForm
│   ├── urls.py               # App-level URL routing
│   └── admin.py              # Admin site registration
├── manage.py                 # Django management CLI
└── README.md
```

---

## Customer Record Schema

Each record stores the following fields:

| Field        | Type          | Description                  |
|--------------|---------------|------------------------------|
| `first_name` | CharField     | Customer's first name        |
| `last_name`  | CharField     | Customer's last name         |
| `email`      | EmailField    | Customer's email address     |
| `phone`      | CharField     | Phone number                 |
| `address`    | CharField     | Street address               |
| `city`       | CharField     | City                         |
| `state`      | CharField     | State                        |
| `zipcode`    | CharField     | ZIP / postal code            |
| `created_at` | DateTimeField | Timestamp (auto-generated)   |

---

## API Routes

| URL Pattern            | Method | Description                  | Auth Required |
|------------------------|--------|------------------------------|---------------|
| `/`                    | GET/POST | Home — login form or record list | No (login) / Yes (records) |
| `/register/`           | GET/POST | User registration            | No            |
| `/logout/`             | GET    | Log out current user         | Yes           |
| `/record/<id>/`        | GET    | View a single record         | Yes           |
| `/add_record/`         | GET/POST | Add a new customer record  | Yes           |
| `/update_record/<id>/` | GET/POST | Update an existing record  | Yes           |
| `/delete/<id>/`        | GET    | Delete a record              | Yes           |
| `/admin/`              | —      | Django admin panel           | Superuser     |

---

## License

This project is open-source and available under the [MIT License](https://opensource.org/licenses/MIT).
