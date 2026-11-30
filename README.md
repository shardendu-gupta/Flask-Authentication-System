# Flask Authentication System

A Flask-based Authentication System that provides user registration, email OTP verification, login, password recovery, profile management, and account security features.

The project is built using Flask, Flask-SQLAlchemy, Flask-Login, Flask-WTF, Flask-Mail, and Flask-Bcrypt.

## Features

### 1. User Authentication
- User registration with username, email, and password.
- Email OTP verification during registration.
- Secure password hashing using Flask-Bcrypt.
- User login and logout.
- Protected routes using Flask-Login.

### 2. Password Management
- Forgot password functionality.
- Email OTP verification for password recovery.
- OTP expiration after 100 seconds.
- Resend OTP functionality.
- Reset password with confirmation.
- Change password after login.

### 3. Profile Management
- View user profile.
- Update username and full name.
- Add and update profile bio.
- Upload and update profile picture.
- Delete user account.

### 4. Security & Validation
- Password hashing and password verification.
- Form validation using Flask-WTF.
- Email validation.
- Password confirmation validation.
- Username and email uniqueness checks.
- Session-based OTP verification.
- Login-required authentication for protected pages.

## Technologies Used

- **Python** – Backend Programming
- **Flask** – Web Framework
- **Flask-SQLAlchemy** – Database ORM
- **Flask-Login** – User Authentication and Session Management
- **Flask-WTF** – Form Handling and Validation
- **Flask-Mail** – Email OTP Verification
- **Flask-Bcrypt** – Password Hashing
- **WTForms** – Form Fields and Validators
- **SQLite / MySQL** – Database (depending on configuration)
- **HTML, CSS** – Frontend
- **Git & GitHub** – Version Control

## Project Structure

```text
flask_authentication_system/
│
├── app/
│   ├── auth/
│   │   ├── forms.py
│   │   └── routes.py
│   │
│   ├── static/
│   │   ├── css/
│   │   └── uploads/
│   │
│   ├── templates/
│   │   └── auth/
│   │       ├── change_password.html
│   │       ├── edit_profile.html
│   │       ├── forgot.html
│   │       ├── index.html
│   │       ├── join.html
│   │       ├── login.html
│   │       ├── logout.html
│   │       ├── new_password.html
│   │       ├── profile.html
│   │       ├── register.html
│   │       ├── register_verify.html
│   │       ├── security.html
│   │       └── verify.html
│   │
│   ├── __init__.py
│   ├── extensions.py
│   └── models.py
│
├── .env
├── .gitignore
├── config.py
├── pyproject.toml
├── README.md
├── requirements.txt
└── run.py
```

## Application Routes

| Route | Description |
|---|---|
| `/` | Home Page |
| `/register` | User Registration |
| `/register_verify` | Registration OTP Verification |
| `/resend_register_otp` | Resend Registration OTP |
| `/login` | User Login |
| `/forget` | Forgot Password |
| `/verify` | Password Reset OTP Verification |
| `/resend_otp` | Resend Password Reset OTP |
| `/new_password` | Reset Password |
| `/profile` | User Profile & Picture Upload |
| `/edit_profile` | Edit Profile |
| `/change_password` | Change Password |
| `/security` | Security Page |
| `/join` | Join Page |
| `/logout` | User Logout |
| `/delete_account` | Delete Account |

## Learning Outcomes

Through this project, I gained practical experience in:

- Building authentication systems using Flask.
- Implementing Flask Application Factory and Blueprints.
- Working with Flask-SQLAlchemy and database models.
- Managing user sessions with Flask-Login.
- Sending email OTPs using Flask-Mail.
- Implementing password hashing with Flask-Bcrypt.
- Handling forms and validations using Flask-WTF.
- Managing user profiles and file uploads.
- Organizing a Flask application using a modular project structure.

## Future Improvements

- Improve OTP security and rate limiting.
- Add stronger password policies.
- Improve file upload validation and security.
- Add automated testing.
- Improve deployment configuration.

## Author

**Shardendu Prakash Gupta**

- GitHub: https://github.com/shardendu-gupta

---

**Project:** Flask Authentication System  
**Category:** Python Backend Development  
**Framework:** Flask
