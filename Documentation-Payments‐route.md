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