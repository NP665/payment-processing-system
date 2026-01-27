# Testing Strategy

## Objective
To ensure correctness, reliability, and stability of the payment processing system.

---

## Test Types
- Unit tests for service logic
- API-level tests for endpoint validation
- Authentication tests for JWT handling

---

## Tools Used
- Pytest
- pytest-cov for coverage reporting

---

## Coverage Goal
Minimum 60% unit test coverage as required by the assignment.

---

## Approach
- Mock external payment gateway calls where required
- Validate successful and failure scenarios
- Ensure database persistence logic is exercised

---

Testing is automated and repeatable using standard pytest commands.
