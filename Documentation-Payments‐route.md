# Create Checkout Session
## Endpoint
```
POST /payments/checkout
```
## Description
Creates a Stripe Checkout Session and returns a url that the client can redirect the user to.
Supports two modes:
• payment: One-time payment used to add credits to the user account

• subscription: Monthly membership subscription (small, medium, allin)

### Authentication
• Requires valid JWT

### Request Body
• mode (required): payment or subscription

• amount (required if mode = payment): Number between 10 and 5000 (SEK)

• tier (required if mode = subscription): small, medium, or allin

### Example Usage (Credits / One-time payment)
```
POST /payments/checkout
Authorization: Bearer <token>
Content-Type: application/json

{
  "mode": "payment",
  "amount": 250
}
```

### Example Usage (Membership / Subscription)
```
POST /payments/checkout
Authorization: Bearer <token>
Content-Type: application/json

{
  "mode": "subscription",
  "tier": "medium"
}
```
### Result
• 200: Returns a Stripe Checkout URL

• Client should redirect the user to the returned URL

### Error Responses
• 400: Invalid mode

• 400: Invalid amount

• 400: Invalid tier

• 401: Unauthorized

# Confirm Checkout Session
## Endpoint
```
POST /payments/confirm
```
## Description
Confirms that a Stripe Checkout Session was successfully paid and applies the result to the authenticated user:
• If session mode is payment: adds credits to the user account and logs a PaymentEvent

• If session mode is subscription: activates membership, stores Stripe subscription data, logs a PaymentEvent, and refreshes the auth cookie

This endpoint is idempotent: if the session was already processed, it returns alreadyProcessed: true.

### Authentication
• Requires valid JWT

### Request Body
• sessionId (required): Stripe Checkout Session ID

### Example Usage
```
POST /payments/confirm
Authorization: Bearer <token>
Content-Type: application/json

{
  "sessionId": "cs_test_a1b2c3..."
}
```
### Result (Credits)
• Adds credits to user (user.credit += amountSek)

• Creates PaymentEvent with type = credits

### Success Response Example (Credits)
```
{
  "ok": true,
  "creditAdded": 250
}
```

### Result (Membership)

• Updates user membership fields:

•	membership.tier

•	membership.status

•	membership.stripeSubscriptionId

•	membership.currentPeriodEnd

• Creates PaymentEvent with type = membership

• Issues updated auth cookie (so clients immediately see updated membership)

### Success Response Example (Membership)
```
{
  "ok": true,
  "membershipActivated": true,
  "tier": "medium",
  "status": "active",
  "currentPeriodEnd": "2026-02-28T12:00:00.000Z"
}
```
### Error Responses
• 400: Missing sessionId

• 400: Payment not completed

• 400: Missing tier/subscriptionId

• 400: Unknown session mode

• 401: Unauthorized

• 500: Confirm failed

# Get Checkout Session Details
## Endpoint
```
GET /payments/checkout/{id}
```
## Description
Fetches and returns a simplified view of a Stripe Checkout Session.
Useful for third-party clients or admin tooling to display payment details and purchased items.

### Path Parameters
• id (required): Stripe Checkout Session ID

### Example Usage
```
GET /payments/checkout/cs_test_a1b2c3...
```

### Result
Returns payment status, totals, customer email (if available), and line items.

### Success Response Example
```
{
  "id": "cs_test_a1b2c3...",
  "amount_total": 25000,
  "currency": "sek",
  "payment_status": "paid",
  "customer_email": "john.doe@example.com",
  "created": 1738000000,
  "line_items": [
    {
      "id": "li_123",
      "description": "Credit pot 250 kr",
      "quantity": 1,
      "amount_subtotal": 25000,
      "amount_total": 25000
    }
  ]
}
```
### Error Responses
• 400: Kunde inte hämta betalningsinformationen

# Net Volume Stats (Stripe Balance Transactions)
## Endpoint
```
GET /payments/stats/net-volume
```
## Description
Returns aggregated Stripe balance transaction statistics grouped by day:
• gross amount

• fee amount

• net amount

• transaction count

If from and to are not provided, the default range is the last 30 days.

### Query Parameters
• from (optional): Date string (e.g. 2026-01-01)

• to (optional): Date string (e.g. 2026-01-31)

### Example Usage (Default last 30 days)
```
GET /payments/stats/net-volume
```

### Result
Returns stats per day in SEK.

### Success Response Example
```
{
  "from": 1735689600,
  "to": 1738368000,
  "currency": "SEK",
  "days": [
    {
      "date": "2026-01-10",
      "gross": 700,
      "fee": 25.6,
      "net": 674.4,
      "count": 2
    }
  ]
}
```

### Error Responses
• 500: Could not fetch net volume stats
