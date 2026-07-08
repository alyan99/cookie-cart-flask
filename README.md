# Cookie Cart Flask Application

A secure, lightweight e-commerce shopping cart system built using Python and the Flask framework. This application utilizes client-side browser cookies for dynamic state management and features a robust SQLite backend coupled with structured security logging.

## 🚀 Features

- **Dynamic Shopping Cart:** Client-side session management using secure browser cookies.
- **User Authentication:** Safe registration, login, and session tracking using `Flask-Login` and `UserMixin`.
- **Database Architecture:** Relational storage handled via SQLite utilizing strictly parameterized queries to prevent SQL Injection vulnerabilities.
- **Admin Dashboard:** A dedicated interface for store management and administrative operations.
- **Security Auditing:** Structured server-side logging (`audit.py`) tracking critical events and administrative activities.

## 🛠️ Tech Stack

- **Backend:** Python, Flask, Flask-Login
- **Database:** SQLite
- **Frontend:** HTML5, CSS3, JavaScript

## 📦 Project Structure

```text
├── static/
│   ├── cart.js
│   └── style.css
├── templates/
│   ├── activity.html
│   ├── admin_dashboard.html
│   ├── base.html
│   ├── cart.html
│   ├── checkout_success.html
│   ├── index.html
│   ├── login.html
│   └── signup.html
├── app.py
├── audit.py
├── database.py
├── models.py
├── requirements.txt
└── update_admin.py
