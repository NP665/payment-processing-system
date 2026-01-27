# System Architecture

## High-Level Architecture
The system follows a standard layered architecture:

Client → API Layer → Service Layer → Payment Gateway / Database

---

## API Layer
- Exposes REST endpoints for payment actions
- Secured using JWT authentication
- Performs request validation

---

## Service Layer
- Contains business logic for payments
- Handles interaction with Authorize.Net Sandbox API
- Manages transaction state transitions

---

## Payment Flows Implemented

### Purchase
- Auth + Capture in a single request

### Authorize
- Creates an authorization transaction without capture

### Capture
- Captures a previously authorized transaction

### Cancel
- Voids a transaction before capture

### Refund
- Supports both full and partial refunds

---

## Database Schema

### Order
- id
- amount
- status
- created_at

### Transaction
- id
- order_id
- transaction_id (Authorize.Net)
- type
- amount
- status
- created_at

---

The database ensures traceability of all payment-related actions.
