# Cozy Haven — Hotel Room Management & Booking System

A full-stack hotel room booking web application built with **Python**, **Django 5**, **SQLite**, and **Bootstrap 5**.

## Features
- **User Authentication:** Guest registration, login, and logout using Django's built-in authentication system.
- **Room Catalog & Filtering:** Browse rooms by category (`Standard`, `Deluxe`, `Suite`, `Connecting`) with multi-image views, amenities, features, and policies.
- **Room Booking:** Reserve rooms by check-in date, stay duration, and guest count with automatic total rent calculation.
- **Email Notifications:** Sends booking confirmation and cancellation emails via SMTP.
- **Booking Management:** View active reservations under **Booked List** and cancel bookings.
- **Admin Panel:** Manage rooms and bookings via Django Admin.

## Tech Stack
- **Backend:** Python, Django 5.0.6, SQLite
- **Frontend:** HTML5, CSS3, Bootstrap 5.3, Font Awesome 6.5

## Local Setup
1. Clone the repository and enter the project directory:
   ```bash
   git clone https://github.com/RishikaSunil/Hotel.git
   cd Hotel
   ```
2. Create and activate a virtual environment, then install dependencies:
   ```bash
   python -m venv venv
   # Windows:
   venv\Scripts\activate
   # macOS/Linux:
   source venv/bin/activate

   pip install django pillow
   ```
3. Copy `.env.example` to `.env` and set your own `DJANGO_SECRET_KEY`, `EMAIL_HOST_USER`, and `EMAIL_HOST_PASSWORD`:
   ```bash
   cp .env.example .env
   ```
4. Apply database migrations and start the development server:
   ```bash
   cd hotel
   python manage.py migrate
   python manage.py createsuperuser
   python manage.py runserver
   ```
