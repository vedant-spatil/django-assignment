# Healthcare Backend API

A production-ready RESTful API for healthcare management. This system handles medical staff registry, patient records, and doctor-patient assignments with a focus on security and data integrity.

## Key Functional Logic
- **Data Privacy**: Implemented `get_queryset` filtering to ensure users can only access patient records they personally created.
- **Relational Integrity**: Used PostgreSQL with Many-to-Many logic for Patient-Doctor mappings, including unique constraints to prevent duplicate assignments.
- **Scalability**: Structured as a modular Django project with separate apps for `accounts` and `clinic`.

## Tech Stack
- **Framework**: Django 5.x & Django REST Framework
- **Database**: PostgreSQL 16
- **Auth**: JWT (JSON Web Tokens) via `simplejwt`
- **Containerization**: Docker & Docker Compose

## Getting Started (Dockerized)

### 1. Clone & Configure
Create a `.env` file in the root directory:
```env
DEBUG=True
SECRET_KEY=django-insecure-key-use-something-strong-in-prod
DB_NAME=healthcare_db
DB_USER=postgres
DB_PASSWORD=postgres
DB_HOST=db
DB_PORT=5432