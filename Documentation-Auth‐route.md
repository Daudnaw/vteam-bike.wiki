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

# Get Current User
## Endpoint
```
GET /auth/me
```
## Description
Returns the currently authenticated user based on the JWT.
Intended for third-party clients to retrieve session user information.

### Authentication
• Requires valid JWT

### Result
Returns the authenticated user as JSON.

### Error Responses
• 401: Unauthorized

• 404: User not found

# Register User
## Endpoint
```
POST /auth/register
```
## Description
Creates a new user account using email and password.
Returns the created user without password fields.

### Authentication
• None

### Request Body
• firstName (required): User first name

• lastName (required): User last name

• email (required): Email address

• password (required): Plain text password

### Example Usage
```
POST /auth/register
Content-Type: application/json

{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john.doe@example.com",
  "password": "secret123"
}
```

### Result
• 201: User successfully registered

### Error Responses
• 400: Missing or invalid fields

# Login User
## Endpoint
```
POST /auth/login
```
## Description
Authenticates a user using email and password and returns a JWT.

### Authentication
• None

### Request Body
• email (required): Email address

• password (required): Plain text password

### Example Usage
```
POST /auth/login
Content-Type: application/json

{
  "email": "john.doe@example.com",
  "password": "secret123"
}
```

### Result
• 200: Authenticated user and JWT token

### Error Responses
• 400: Missing credentials

• 401: Invalid credentials

# Change Password
## Endpoint
```
PUT /auth/change-password
```
## Description
Changes the password of the currently authenticated user.
The user is identified using the sub claim from the JWT.

### Authentication
• Requires valid JWT

### Request Body
• oldPassword (required): Current password

• newPassword (required): New password

### Example Usage
```
PUT /auth/change-password
Authorization: Bearer <token>
Content-Type: application/json

{
  "oldPassword": "oldSecret",
  "newPassword": "newSecret"
}
```

### Result
• 200: Password updated successfully

### Error Responses
• 400: Missing credentials

• 401: Invalid password

• 404: User not found

# Update User (Admin only)
## Endpoint
```
PUT /users/{id}
```
## Description
Updates an existing user by user ID.
This endpoint is restricted to administrators and does not allow updating password-related fields.

### Authentication
• Requires a valid authenticated session

• Requires admin role

### Path Parameters
• id (required): User ID

### Request Body
Allowed fields:
• firstName

• lastName

• email

• role

### Forbidden fields:
• password

• salt

### Example Usage
```
PUT /users/64cfd2a91a23e91d8c1e1234
Authorization: Bearer <admin-token>
Content-Type: application/json

{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john.doe@example.com",
  "role": "admin"
}
```

### Result
• 200: User successfully updated

### Error Responses
• 400: Invalid payload

• 401: Unauthorized

• 403: Forbidden fields included

• 404: User not found
