Payment Processing System

Overview

A web-based payment processing application built using Python and Flask with Stripe API integration. The project provides user registration, login, secure authentication, payment creation, and transaction tracking with SQLite database storage

Features

- User Registration and Login
- JWT-Based Authentication
- Secure Password Hashing
- Stripe Payment Integration
- Create and Process Payment Intents
- Payment Status Tracking
- Transaction History
- User Dashboard
- SQLite Database Management

Technologies Used

- Python
- Flask
- SQLite
- SQLAlchemy
- Stripe API
- JWT Authentication
- HTML
- CSS
- JavaScript

Project Structure

Payment-Processing-System/
    app.py
    setup_db.py
    requirements.txt
    checkout.html
    dashboard.html
    dashboard_test.html
    login.html
    register.html

Installation and Setup

Clone the Repository

```bash
git clone https://github.com/Himanshu11710/Payment-Processing-System.git
```

Navigate to Project Directory

```bash
cd Payment-Processing-System
```

Install Dependencies

```bash
pip install -r requirements.txt
```

Environment Configuration

Configure the following environment variables before running the application

```env
STRIPE_SECRET_KEY=your_stripe_secret_key
STRIPE_PUBLISHABLE_KEY=your_stripe_publishable_key
JWT_SECRET_KEY=your_secure_secret_key
```

Run the Application

```bash
python app.py
```

Open your browser and visit

http://localhost:5000

API Endpoints

- POST /register – Register a new user
- POST /login – Authenticate user
- GET /profile – Get user profile
- POST /create-payment – Create a payment
- GET /payments – View all payments
- GET /my-payments – View user payments
- GET /payment-status/ – Check payment status

Learning Outcomes

- Building REST APIs using Flask
- Implementing JWT authentication
- Integrating third-party payment gateways
- Working with relational databases
- Managing payment transactions and status tracking

Security Note

Use Stripe test API keys during development and never upload secret keys or credentials to GitHub

Author

Himanshu Yadav

GitHub: https://github.com/Himanshu11710
