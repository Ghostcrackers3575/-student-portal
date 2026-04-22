# Student Portal

A simple web application for students to submit assignments with secure database handling.

## Features

- User registration and login
- Assignment submission with file upload
- Secure password hashing
- SQL injection protection via SQLAlchemy ORM
- File upload security with allowed extensions
- Session-based authentication

## Setup

1. Install dependencies:
   ```
   pip install -r requirements.txt
   ```

2. Run the application:
   ```
   python app.py
   ```

3. Open your browser and go to `http://127.0.0.1:5000/`

4. Register a new account or login.

## Security Measures

- Passwords are hashed using Werkzeug's security functions
- Database queries use SQLAlchemy ORM to prevent SQL injection
- File uploads are restricted to safe extensions and use secure filenames
- Session management with Flask-Login
- CSRF protection with Flask-WTF (forms are protected)

## Database

The application uses SQLite for simplicity. The database file `student_portal.db` will be created automatically on first run.

## File Uploads

Uploaded files are stored in the `uploads/` directory. Only certain file types are allowed: txt, pdf, png, jpg, jpeg, gif, doc, docx.

## Troubleshooting

- If you encounter issues with the database, delete `student_portal.db` and restart the app.
- Ensure the `uploads/` directory exists and is writable.
- For production, change the SECRET_KEY and consider using a more robust database like PostgreSQL.