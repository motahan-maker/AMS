# Airline Management System (AMS)

A professional, refactored, and secured Django-based Airline Management System. This project handles flight bookings, user authentication, secure payments, and administrative tasks with a focus on security and architectural best practices.

## 🚀 Key Features

- **Secure Authentication**: Custom user model with protected registration flows.
- **Flight Management**: Search, view, and book flights across various routes.
- **Payment Integration**: Secure transaction processing via Stripe.
- **Admin Dashboard**: Comprehensive management interface for staff.
- **REST API**: Scalable API endpoints built with Django Rest Framework.
- **Deployment Ready**: Configured with WhiteNoise and Gunicorn for production.

## 🛠 Improvements & Fixes

- **Security**: Moved all sensitive keys (Secret Key, Stripe Keys) to environment variables using `python-decouple`.
- **Architecture**: Reorganized into modular apps (`core`, `user_auth`, `booking`, etc.) for better maintainability.
- **Bug Fixes**: Resolved critical runtime errors in the booking cancellation logic.
- **Validation**: Implemented custom forms to prevent unauthorized administrative registrations.

## 📂 Project Structure

```text
airline_management_system/
├── airline_management_system/  # Core settings and configuration
├── core/                       # Flight, Aircraft, and Airport logic
├── user_auth/                  # Custom user models and authentication
├── booking/                    # Reservation and cancellation system
├── payment/                    # Stripe integration and payment processing
├── api/                        # RESTful API endpoints
├── templates/                  # Modular HTML templates
├── static/                     # CSS and frontend assets
├── manage.py                   # Django management script
└── requirements.txt            # Project dependencies
```

## ⚙️ Setup Instructions

1. **Clone the repository**:
   ```bash
   git clone https://github.com/motahan-maker/airline_management_system.git
   cd airline_management_system
   ```

2. **Create a virtual environment**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Environment Variables**:
   Create a `.env` file based on `.env.example`:
   ```text
   SECRET_KEY=your_secret_key
   DEBUG=True
   STRIPE_PUBLIC_KEY=your_stripe_public_key
   STRIPE_SECRET_KEY=your_stripe_secret_key
   DATABASE_URL=sqlite:///db.sqlite3
   ```

5. **Database Setup**:
   ```bash
   python manage.py migrate
   python manage.py createsuperuser
   ```

6. **Run the Application**:
   ```bash
   python manage.py runserver
   ```

## 🌐 Deployment

This project is configured for easy deployment on platforms like Heroku, Railway, or Render.
- Uses **WhiteNoise** for efficient static file serving.
- Includes a **Procfile** for production process management.
- Supports **PostgreSQL** via `dj-database-url`.

## 📄 License

This project is licensed under the MIT License.
