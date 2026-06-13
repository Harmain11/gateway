# gateway

A Django-based payment gateway integration project utilizing Razorpay for managing subscriptions, payments, and transaction verifications.

## Overview

This project is a web application built with Django that facilitates payment processing through Razorpay. It allows users to create subscription orders, complete payments, and handles verification of payment signatures to ensure transaction integrity. The app records successful transactions in the database and provides user-friendly feedback on payment success or failure.

## Features

- Subscription page offering a membership plan with detailed benefits.
- Creation of payment orders using Razorpay API.
- Payment verification using Razorpay's signature validation.
- Recording of transaction details in the database.
- User-facing pages for payment success and failure notifications.
- Integration with Razorpay Python SDK for API communication.
- Admin interface to view recorded transactions.

## Tech Stack

- Python 3.x
- Django 4.2
- Razorpay Python SDK
- SQLite (default Django database)
- Bootstrap 5 for frontend styling
- jQuery for AJAX requests
- python-dotenv for environment variable management

## Folder Structure

```
django/
├── djrzpay/                      # Django project configuration files (settings, URLs, WSGI, ASGI)
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── manage.py                    # Django project management script
├── payment/                     # Django app for payment processing
│   ├── admin.py                 # Admin registration for Transaction model
│   ├── apps.py                  # App configuration
│   ├── migrations/              # Database migrations
│   ├── models.py                # Transaction model definition
│   ├── razorpay/                # Razorpay integration code
│   │   ├── __init__.py          # Razorpay client setup using API keys from settings
│   │   └── main.py              # RazorpayClient class for order creation and signature verification
│   ├── templates/               # HTML templates for payment pages
│   │   ├── payment_failed.html
│   │   ├── payment_success.html
│   │   └── subscription.html
│   ├── tests.py                 # Placeholder for tests
│   ├── urls.py                  # URL routing for payment app
│   └── views.py                 # Views handling subscriptions, order creation, payment verification, success, and failure pages
```

## Setup

1. **Install VS Code** (optional, for development):
   - Download and install from [https://code.visualstudio.com/](https://code.visualstudio.com/).

2. **Open the Project**:
   - Open the project folder in VS Code or your preferred IDE.

3. **Install Python and Dependencies**:
   - Ensure Python 3.x is installed.
   - Open the terminal in the project root (where `manage.py` is located).
   - Run the following command to install required packages:
     ```
     pip install django python-dotenv razorpay
     ```

4. **Configure Environment Variables**:
   - Create a `.env` file in the project root.
   - Add your Razorpay API credentials:
     ```
     RAZORPAY_KEY_ID=your_razorpay_key_id_here
     RAZORPAY_KEY_SECRET=REDACTED_SECRET
     ```

5. **Apply Database Migrations**:
   ```
   python manage.py migrate
   ```

6. **(Optional) Create Superuser for Admin Panel**:
   ```
   python manage.py createsuperuser
   ```

## Usage

1. **Start Development Server**:
   ```
   python manage.py runserver
   ```

2. **Access Application**:
   - Open your browser and go to [http://127.0.0.1:8000/](http://127.0.0.1:8000/).
   - The subscription page is shown where users can initiate a payment.

3. **Make a Payment**:
   - Click the "Upgrade now" button to trigger Razorpay checkout.
   - Complete the payment using Razorpay's payment interface.

4. **Payment Verification**:
   - After payment, the app verifies the payment signature.
   - On success, transaction details are stored, and a success page is displayed.
   - On failure, a failure page is shown.

5. **Admin Panel**:
   - Visit [http://127.0.0.1:8000/admin/](http://127.0.0.1:8000/admin/) to view recorded transactions (login required).

## Status

This project is under active development.