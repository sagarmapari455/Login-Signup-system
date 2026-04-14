# 🔐 AuthFlow — Flask MySQL Authentication System

A modern, secure, and fully-featured **user authentication system** built with **Flask**, **MySQL**, and **bcrypt**. Features a premium dark-mode UI with glassmorphism design, animated effects, and a fully responsive layout.

---

## ✨ Features

- 🔒 **Secure Password Hashing** — bcrypt with salted hashing
- 🛡️ **CSRF Protection** — via Flask-WTF hidden tokens
- 📧 **Email Validation** — duplicate email detection on registration
- 🔑 **Session Management** — Flask server-side sessions
- 🎨 **Premium Dark UI** — glassmorphism cards, gradient accents, micro-animations
- 📱 **Fully Responsive** — mobile-first layout with custom CSS
- ⚡ **Lightweight** — no heavy frontend frameworks, pure Vanilla CSS

---

## 🖥️ Pages

| Route | Page | Description |
|---|---|---|
| `/` | Landing Page | Hero section with CTA buttons and feature highlights |
| `/register` | Register | Create a new account with name, email & password |
| `/login` | Login | Sign in with email & password |
| `/dashboard` | Dashboard | View account info (protected route) |
| `/logout` | Logout | Clears session and redirects to login |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python 3, Flask |
| Database | MySQL (via Flask-MySQLdb) |
| Forms | Flask-WTF, WTForms |
| Auth | bcrypt |
| Frontend | HTML5, Vanilla CSS, Bootstrap Icons |
| Fonts | Google Fonts — Inter & Space Grotesk |

---

## 📁 Project Structure

```
flask-mysql-auth-system/
│
├── app.py                  # Main Flask application & routes
│
└── templates/
    ├── app.html            # Base layout (navbar, CSS design system, footer)
    ├── index.html          # Landing / home page
    ├── login.html          # Login form
    ├── register.html       # Registration form
    └── dashboard.html      # User dashboard (protected)
```

---

## ⚙️ Setup & Installation

### 1. Clone the repository
```bash
git clone https://github.com/your-username/flask-mysql-auth-system.git
cd flask-mysql-auth-system
```

### 2. Create a virtual environment
```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

### 3. Install dependencies
```bash
pip install flask flask-wtf flask-mysqldb bcrypt email-validator
```

### 4. Set up the MySQL database

Open MySQL and run:
```sql
CREATE DATABASE mydatabase;

USE mydatabase;

CREATE TABLE users (
    id       INT AUTO_INCREMENT PRIMARY KEY,
    name     VARCHAR(100)  NOT NULL,
    email    VARCHAR(150)  NOT NULL UNIQUE,
    password VARCHAR(255)  NOT NULL
);
```

### 5. Configure the app

In `app.py`, update the MySQL configuration to match your setup:
```python
app.config['MYSQL_HOST']     = 'localhost'
app.config['MYSQL_USER']     = 'root'
app.config['MYSQL_PASSWORD'] = 'your_password'
app.config['MYSQL_DB']       = 'mydatabase'
app.secret_key               = 'your_secret_key_here'
```

### 6. Run the application
```bash
python app.py
```

Open your browser and navigate to:
```
http://127.0.0.1:5000
```

---

## 🔐 Security Notes

- Passwords are **never stored in plain text** — bcrypt hashes with random salts are used.
- All forms are protected against **CSRF attacks** via Flask-WTF tokens.
- The `/dashboard` route is **session-protected** — unauthenticated users are redirected to `/login`.
- Email uniqueness is enforced at **both the application and database level**.

---

## 📸 UI Preview

> Dark-mode glassmorphism design with purple/pink gradients, animated background blobs, icon inputs, and stat cards on the dashboard.

### Pages
- **Landing** — Hero section with gradient headline & feature pills
- **Login / Register** — Glassmorphism auth cards with icon-embedded inputs
- **Dashboard** — Avatar, stat cards, and an account info table

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

---

<div align="center">
  Made with ❤️ using Flask & MySQL
</div>
