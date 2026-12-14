# Concurrency Guarantees

## 1. Booking Date Validation
Booking dates use half-open intervals [check-in, check-out). This allows one booking to check out on the same day another checks in. Overlapping bookings are rejected.

## 2. Booking Availability
Database transactions and PostgreSQL advisory locks serialize competing booking requests for the same property and room type. Database exclusion constraints provide additional protection against overlapping room reservations.

## 3. Idempotency
Idempotency keys prevent duplicate booking creation when clients retry requests. Request hashes help identify whether a repeated key is being used with the same request.

## 4. Webhook Processing
Webhook signatures are verified before processing. Event IDs are used to identify duplicate events so that retries do not apply the same event more than once.
