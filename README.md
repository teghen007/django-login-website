# Django Login Website

A simple and beautiful Django website with user authentication features including login, logout, and signup functionality.

## Features

- **User Authentication**: Login, logout, and signup functionality
- **Beautiful UI**: Modern Bootstrap-based responsive design
- **User Profile**: View user account information
- **Secure**: CSRF protection and Django's built-in security features
- **Responsive**: Works on desktop and mobile devices

## Setup Instructions

1. **Activate Virtual Environment**:
   ```bash
   venv\Scripts\Activate.ps1  # Windows PowerShell
   # or
   venv\Scripts\activate      # Windows Command Prompt
   ```

2. **Install Dependencies** (if not already installed):
   ```bash
   pip install django
   ```

3. **Run Database Migrations**:
   ```bash
   python manage.py migrate
   ```

4. **Create Superuser** (optional):
   ```bash
   python manage.py createsuperuser
   ```

5. **Start Development Server**:
   ```bash
   python manage.py runserver
   ```

6. **Open Browser**: Navigate to `http://127.0.0.1:8000/`

## Available URLs

- `/` - Home page
- `/accounts/login/` - Login page
- `/accounts/logout/` - Logout (redirects to home)
- `/signup/` - User registration page
- `/profile/` - User profile page (requires login)
- `/admin/` - Django admin interface

## Default Admin Account

- **Username**: admin
- **Password**: (created during setup)

## How to Use

1. **Create Account**: Click "Sign Up" and fill in your details
2. **Login**: Use your username and password to log in
3. **View Profile**: Click "Profile" to see your account information
4. **Logout**: Click "Logout" to end your session

## Customization

- **Templates**: Located in `templates/` directory
- **Views**: Located in `accounts/views.py`
- **URLs**: Located in `login/urls.py`
- **Settings**: Located in `login/settings.py`

## Security Features

- CSRF protection enabled
- Password validation
- Session management
- Login required decorators for protected views

## Technologies Used

- **Backend**: Django 5.2.5
- **Frontend**: Bootstrap 5.3.0
- **Database**: SQLite (default)
- **Authentication**: Django's built-in auth system

## File Structure

```
login/
├── accounts/          # User authentication app
│   ├── views.py      # View functions
│   ├── models.py     # Database models
│   └── admin.py      # Admin interface
├── templates/         # HTML templates
│   ├── base.html     # Base template
│   ├── home.html     # Home page
│   ├── profile.html  # User profile
│   └── registration/ # Auth templates
│       ├── login.html
│       └── signup.html
├── login/            # Project settings
│   ├── settings.py   # Django settings
│   └── urls.py       # URL configuration
└── manage.py         # Django management script
```

## Troubleshooting

- **Port already in use**: Change port with `python manage.py runserver 8001`
- **Database errors**: Run `python manage.py migrate`
- **Template errors**: Check template syntax and file paths
- **Import errors**: Ensure virtual environment is activated

## Next Steps

- Add password change functionality
- Implement user profile editing
- Add email verification
- Create user dashboard with more features
- Add social authentication (Google, Facebook, etc.)
