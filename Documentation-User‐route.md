# Get User By ID
## Endpoint
```
GET /v1/users/{id}
```

## Description
Returns a user by user ID.

### Path Parameters
• id (required): User ID

### Example Usage
```
GET /v1/users/64cfd2a91a23e91d8c1e1234
```

### Result
• 200: Returns user object (password and salt are removed by toJSON())

### Error Responses
• 404: User not found

• 500: Server error

# Get All Users
## Endpoint
```
GET /v1/users
```

## Description
Returns a list of all users.

### Example Usage
```
GET /v1/users
```

### Result
• 200: Returns array of users (password and salt are removed by toJSON())

### Error Responses
• 500: Server error

# Update Authenticated User (Me)
## Endpoint
```
PUT /v1/users/me
```

## Description
Updates the authenticated user based on the user id (sub) from the JWT.
This endpoint is intended for third-party clients to update profile information.
Forbidden fields:

	•	password

	•	salt

	•	role

If any forbidden field is included, the request is rejected with 403.

### Authentication
• Requires valid JWT

### Request Body
Allowed fields:

• firstName (string)

• lastName (string)

• email (string)

• credit (number, min 0)

• membership (object) fields (tier/status/stripeSubscriptionId/currentPeriodEnd)

Forbidden fields:

• password

• salt

• role

### Example Usage
```
PUT /v1/users/me
Authorization: Bearer <token>
Content-Type: application/json

{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john.doe@example.com"
}
```

### Result
• 200: Returns updated user object

### Error Responses
• 401: Unauthorized

• 403: Forbidden: password, salt or role cannot be updated via this endpoint

• 404: User not found

• 400: Validation error

# Update User By ID (Admin only)
## Endpoint
```
PUT /v1/users/{id}
```

## Description
Updates a user by ID (admin only).
Password-related fields cannot be updated via this endpoint.

Forbidden fields:

	•	password

	•	salt

### Authentication
• Requires valid JWT

• Admin role required

### Path Parameters
• id (required): User ID

### Request Body
Updatable fields:

• firstName

• lastName

• email

• role

• credit

• membership

Forbidden fields:

• password

• salt

### Example Usage
```
PUT /v1/users/64cfd2a91a23e91d8c1e1234
Authorization: Bearer <admin-token>
Content-Type: application/json

{
  "role": "admin",
  "credit": 500,
  "membership": {
    "tier": "allin",
    "status": "active"
  }
}
```

### Result
• 200: Returns updated user object

### Error Responses
• 401: Unauthorized

• 403: Admins only

• 403: Forbidden field

• 404: User not found (note: current code returns null if not found, consider adding explicit 404)

# Delete User
## Endpoint
```
DELETE /v1/users/{id}
```

## Description
Deletes a user by ID.
Authorization rules:
	
• A normal user may only delete themselves
	
• An admin may delete any user

### Authentication
• Requires valid JWT

### Path Parameters
• id (required): User ID

### Example Usage (Delete self)
```
DELETE /v1/users/64cfd2a91a23e91d8c1e1234
Authorization: Bearer <token>
```

### Example Usage (Admin deletes another user)
```
DELETE /v1/users/64cfd2a91a23e91d8c1e9999
Authorization: Bearer <admin-token>
```

### Result
• 200: Returns deleted user object

### Error Responses
• 401: Unauthorized

• 403: Forbidden: cannot delete other users

• 404: User not found
