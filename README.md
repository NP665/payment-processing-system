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
```bash
docker-compose up --build
