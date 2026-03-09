# TUT Digital Student Card System

A modern Django-based digital student card system for Tshwane University of Technology (TUT). Features secure authentication, digital student cards with QR codes, and a student directory.

## Features

- ✅ **User Authentication** - Secure signup and login with email verification
- ✅ **Registration Proof Upload** - Upload proof of registration during signup
- ✅ **Digital Student Card** - Auto-generated student cards with unique card numbers
- ✅ **QR Code** - Scannable QR codes for card verification
- ✅ **Student Profiles** - View and manage student information
- ✅ **Student Directory** - Search and view other verified students
- ✅ **TUT Branding** - Uses official TUT colors (Blue #005DAA, Gold #FFCD00 AND Red #E21E2C)
- ✅ **Responsive Design** - Works seamlessly on desktop, tablet, and mobile
- ✅ **Modern UI** - Clean and intuitive user interface

## Tech Stack

- **Backend**: Django 4.2
- **Frontend**: Bootstrap 5, HTML5, CSS3, JavaScript
- **Database**: SQLite (changeable to PostgreSQL/MySQL)
- **Image Processing**: Pillow, qrcode
- **Forms**: Django Crispy Forms

## Installation

### Prerequisites

- Python 3.8+
- pip

### Setup Steps

1. **Clone or navigate to project directory**
   ```bash
   cd "C:\Users\kekek\Desktop\System DSC"
   ```

2. **Create and activate virtual environment** (if not already activated)
   ```bash
   python -m venv myenv
   # On Windows:
   myenv\Scripts\activate
   # On macOS/Linux:
   source myenv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   pip install qrcode[pil]
   ```

4. **Create necessary directories**
   ```bash
   mkdir media
   mkdir staticfiles
   ```

5. **Run migrations**
   ```bash
   python manage.py makemigrations accounts
   python manage.py makemigrations cards
   python manage.py migrate
   ```

6. **Create superuser (admin)**
   ```bash
   python manage.py createsuperuser
   ```

7. **Collect static files**
   ```bash
   python manage.py collectstatic --noinput
   ```

8. **Run development server**
   ```bash
   python manage.py runserver
   ```

9. **Access the application**
   - Home: http://localhost:8000/
   - Student Login: http://localhost:8000/accounts/login/
   - Admin: http://localhost:8000/admin/

## Project Structure

```
System DSC/
├── accounts/                      # Authentication app
│   ├── models.py                 # CustomUser model
│   ├── views.py                  # Auth views
│   ├── forms.py                  # Auth forms
│   ├── urls.py                   # Auth URLs
│   ├── admin.py                  # Admin config
│   └── templates/accounts/       # Auth templates
├── cards/                         # Student card app
│   ├── models.py                 # StudentCard, CardActivity
│   ├── views.py                  # Card views
│   ├── urls.py                   # Card URLs
│   ├── admin.py                  # Admin config
│   └── templates/cards/          # Card templates
├── templates/                    # Base templates
├── static/                       # CSS, JS, images
│   ├── css/style.css            # Custom styling (TUT colors)
│   └── js/script.js             # JavaScript functionality
├── media/                        # User uploads (registration proofs, QR codes)
├── tut_student_card/            # Project settings
│   ├── settings.py              # Django settings
│   ├── urls.py                  # Main URLs
│   └── wsgi.py                  # WSGI config
├── manage.py                    # Django management script
└── requirements.txt             # Dependencies
```

## Usage

### For Students

1. **Sign Up**
   - Go to http://localhost:8000/accounts/signup/
   - Fill in your details and upload proof of registration
   - Your student ID (e.g., 21046234)
   - Email address
   - Personal information

2. **View Your Card**
   - Login and go to Dashboard
   - Your digital student card is automatically created
   - Download QR code for verification

3. **Search Students**
   - Use the search feature to find other verified students
   - View their profiles and student cards

4. **Manage Profile**
   - Update your personal information
   - Verify your identity

### For Administrators

1. **Access Admin Panel**
   - Go to http://localhost:8000/admin/
   - Login with superuser credentials

2. **Manage Users**
   - Verify student registrations
   - Manage account information
   - Monitor student card activities

3. **View Reports**
   - Card distribution
   - Student activities
   - Account status

## Customization

### Change TUT Colors

Edit `static/css/style.css`:
```css
:root {
    --tut-blue: #005DAA;    /* Main color */
    --tut-gold: #FFCD00;    /* Accent color */
    --tut-red: #E21E2C;     /* Secondary accent */
    --tut-dark: #003d7a;    /* Darker variant */
}
```

### Enable File Upload Size Limit

Edit `tut_student_card/settings.py`:
```python
DATA_UPLOAD_MAX_MEMORY_SIZE = 5242880  # 5MB
FILE_UPLOAD_MAX_MEMORY_SIZE = 5242880  # 5MB
```

### Configure Email Backend

For production, configure email in `settings.py`:
```python
EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
EMAIL_HOST = 'smtp.gmail.com'
EMAIL_PORT = 587
EMAIL_USE_TLS = True
EMAIL_HOST_USER = 'your-email@gmail.com'
EMAIL_HOST_PASSWORD = 'your-password'
```

## Security Notes

⚠️ **Before going to production:**

1. **Change SECRET_KEY** in `settings.py`
   ```python
   SECRET_KEY = 'your-very-long-random-secret-key'
   ```

2. **Set DEBUG = False** in `settings.py`

3. **Configure ALLOWED_HOSTS** for your domain

4. **Use environment variables** for sensitive data
   ```bash
   pip install python-decouple
   ```

5. **Set up HTTPS**

6. **Configure database** (PostgreSQL recommended for production)

## Troubleshooting

### Port Already in Use
```bash
python manage.py runserver 8001
```

### Migration Issues
```bash
python manage.py makemigrations
python manage.py migrate --run-syncdb
```

### Static Files Not Loading
```bash
python manage.py collectstatic --clear --noinput
```

### File Upload Issues
- Check `media/` folder permissions
- Ensure file size is within limit (max 5MB)
- Allowed formats: PDF, JPG, PNG

## API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/` | GET | Home page |
| `/accounts/signup/` | GET, POST | User registration |
| `/accounts/login/` | GET, POST | User login |
| `/accounts/logout/` | GET | User logout |
| `/accounts/profile/` | GET, POST | User profile management |
| `/cards/dashboard/` | GET | Student dashboard |
| `/cards/card/` | GET | View student card |
| `/cards/card/download/` | GET | Download QR code |
| `/cards/search/` | GET | Search students |
| `/cards/student/<id>/` | GET | View student profile |

## Database Models

### CustomUser
- Extends Django's AbstractUser
- Fields: student_id, phone, date_of_birth, gender, registration_proof, is_verified

### StudentCard
- Unique card per user
- Fields: card_number, qr_code, issue_date, expiry_date, status

### CardActivity
- Logs card usage
- Fields: activity_type (viewed, downloaded, shared, verified), timestamp

## Contributing

To contribute to this project:
1. Create a new branch for your feature
2. Make your changes
3. Test thoroughly
4. Submit a pull request

## License

This project is proprietary to Tshwane University of Technology.

## Support

For issues, questions, or suggestions:
- Email: 220404773@tut4life.ac.za
- Phone: +27 (0)78 102 3613

## Version

- **Version**: 1.0.0
- **Last Updated**: February 2024

---
