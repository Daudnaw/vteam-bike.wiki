# Google OAuth Login
## Endpoint
```
GET /auth/google
```

## Description
Starts the Google OAuth 2.0 login flow using PKCE.
The user is redirected to Google for authentication.

### Authentication
• OAuth 2.0 (Google)

### Query Parameters
• to (optional): Target client (webb or app). Default is webb.

### Result
User is redirected to Google OAuth authorization page.
