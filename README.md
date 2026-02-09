# User Authentication System

User registration and login system with session management and password hashing.

## Features

- User registration with password hashing
- Secure login authentication
- Session management with Flask-Login
- Protected routes requiring authentication
- Password encryption using Werkzeug security

## Technologies

- Python 3.x
- Flask web framework
- SQLAlchemy ORM
- SQLite database
- Jinja2 templating
- Flask-Login for authentication
- Flask-Login for session management
- Werkzeug for password hashing

## Installation

```bash
pip install -r requirements.txt
```

## Running

```bash
python main.py
```

Navigate to `http://localhost:5000` to access the application.

## Security Features

- Passwords are hashed using pbkdf2:sha256
- Session tokens for authenticated users
- Protected routes with login_required decorator
