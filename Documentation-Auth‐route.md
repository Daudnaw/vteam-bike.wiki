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

# Google OAuth Callback
## Endpoint
```
GET /auth/google/callback
```

## Description
Handles the Google OAuth callback.
Validates state and PKCE verifier, creates or links a local user, issues a JWT and redirects the user to the correct client dashboard.

### Authentication
• OAuth 2.0 (Google)

### Query Parameters
• code (required): Authorization code returned by Google

• state (required): State value (must match stored cookie)

### Result
• JWT is issued and stored as HTTP-only cookie

• User is redirected based on role and target client

### Error Responses
• 400: Missing code or state

• 400: Missing PKCE verifier

• 401: Invalid or missing state

# GitHub OAuth Login
## Endpoint
```
GET /auth/github
```

## Description
Starts the GitHub OAuth login flow.
Stores a CSRF state value and redirects the user to GitHub.

### Authentication
• OAuth 2.0 (GitHub)

### Query Parameters
• to (optional): Target client (webb or app). Default is webb.

### Result
User is redirected to GitHub OAuth authorization page.

# GitHub OAuth Callback
## Endpoint
```
GET /auth/github/callback
```

## Description
Handles the GitHub OAuth callback.
Validates state, exchanges code for an access token, fetches user profile and verified email, creates or links a local user, issues a JWT and redirects the user.

### Authentication
• OAuth 2.0 (GitHub)

### Query Parameters
• code (required): Authorization code returned by GitHub

• state (required): State value (must match stored cookie)

### Result
• JWT is issued and stored as HTTP-only cookie

• User is redirected based on role and target client

### Error Responses
• 400: Missing code or state

• 400: No verified email from GitHub

• 401: Invalid or missing state

• 401: No access token returned from GitHub



