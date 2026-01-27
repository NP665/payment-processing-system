# Payment Processing System – Authorize.Net Integration

## Overview
This project is a backend payment processing system built to integrate with the Authorize.Net Sandbox API.  
It demonstrates common payment gateway workflows such as purchase, authorization, capture, cancellation, and refunds.

The application exposes REST APIs secured using JWT authentication and persists order and transaction data in a relational database.

---

## Features
- Purchase (Authorize + Capture in single step)
- Authorize payment (two-step flow)
- Capture authorized payment
- Cancel (Void) payment before capture
- Full and partial refunds
- JWT-based authentication for APIs
- Persistent storage of orders and transactions
- Unit testing with coverage reporting
- Dockerized setup for easy execution

---

## Tech Stack
- Language: Python
- Framework: FastAPI
- Database: PostgreSQL
- ORM: SQLAlchemy
- Authentication: JWT
- Payment Gateway: Authorize.Net Sandbox
- Testing: Pytest
- Containerization: Docker & Docker Compose

---

## Setup Instructions

### Prerequisites
- Docker
- Docker Compose

### Running the Application
docker-compose up --build

The API will be available at:
http://localhost:8000

Environment Configuration:

Authorize.Net sandbox credentials should be configured in environment variables:
AUTHORIZE_NET_API_LOGIN_ID
AUTHORIZE_NET_TRANSACTION_KEY

Running Tests
pytest --cov=app

app/
├── main.py → Application entry point
├── api/ → API route definitions
├── core/ → Configuration and security utilities
├── db/ → Database models and session management
├── schemas/ → Request/response schemas
├── services/ → Business logic and Authorize.Net integration
tests/ → Unit tests
