# E-commerce Project (GreatKart)

A full-featured Django e-commerce platform with user authentication, shopping cart, order management, and payment integration.

## Features

- User authentication and registration
- Product catalog with categories
- Shopping cart functionality
- Order management
- PayPal payment integration
- User profiles
- Admin dashboard
- Responsive design

## Technologies Used

- Django 3.1+
- Python 3.11
- SQLite (development)
- Bootstrap 4
- jQuery
- PayPal SDK

## Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd "E-commerce Project"
```

2. Create a virtual environment:
```bash
python3 -m venv env
source env/bin/activate  # On Windows: env\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Create a `.env` file in the project root with the following variables:
```
SECRET_KEY=your-secret-key-here
DEBUG=True
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_HOST_USER=your-email@gmail.com
EMAIL_HOST_PASSWORD=your-app-password
EMAIL_USE_TLS=True
```

5. Run migrations:
```bash
python manage.py makemigrations
python manage.py migrate
```

6. Create a superuser:
```bash
python manage.py createsuperuser
```

7. Collect static files:
```bash
python manage.py collectstatic
```

8. Run the development server:
```bash
python manage.py runserver
```

## Project Structure

```
E-commerce Project/
├── accounts/          # User authentication and profiles
├── carts/            # Shopping cart functionality
├── category/          # Product categories
├── orders/           # Order management
├── store/            # Product management
├── Ecommerce/        # Main project settings
├── templates/        # HTML templates
├── static/           # Static files (CSS, JS, images)
└── media/            # User uploaded files
```

## Apps

- **accounts**: User registration, login, profiles
- **store**: Product catalog and management
- **carts**: Shopping cart functionality
- **orders**: Order processing and management
- **category**: Product categorization

## Development

The project uses Django's built-in development server. Make sure to set `DEBUG=False` and configure proper `ALLOWED_HOSTS` for production deployment.

## License

This project is for educational purposes.
