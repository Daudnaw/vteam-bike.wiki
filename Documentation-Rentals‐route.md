# Get All Rentals
## Endpoint
```
GET /v1/rentals
```
## Description
Returns a list of all rentals.
Each rental includes populated user fields (firstName, email) and scooter fields (name, status).

### Authentication
• Requires valid JWT

### Example Usage
```
GET /v1/rentals
Authorization: Bearer <token>
```
### Result
• 200: Returns array of rentals

### Error Responses
• 401: Unauthorized

# Get Rental By ID
## Endpoint
```
GET /v1/rentals/{id}
```
## Description
Returns a specific rental by rental document ID.
Includes populated user (firstName, email) and scooter (name, status).

### Authentication
• Requires valid JWT

### Path Parameters
• id (required): Rental document ID

### Example Usage
```
GET /v1/rentals/69792e06ae42c181b8d39274
Authorization: Bearer <token>
```
### Result
• 200: Returns rental object

### Error Responses
• 401: Unauthorized
• 404: Rental not found

# Start Rental
## Endpoint
```
POST /v1/rentals
```
## Description
Starts a rental for the authenticated user.
Validates scooter availability and attempts to send a START command to the scooter via WebSocket.

If the scooter is offline, the rental is not started successfully and a 409 error is returned.

### Authentication
• Requires valid JWT

### Request Body
• scooter (required): Scooter ID

### Example Usage
```
POST /v1/rentals
Authorization: Bearer <token>
Content-Type: application/json

{
  "scooter": "65b1c2d3e4f5a6b7c8d9e000"
}
```
### Result
• 201: Rental created and started

• START command sent to scooter

### Error Responses
• 400: Scooter is required

• 401: Unauthorized

• 404: User not found

• 404: Scooter not found

• 409: Scooter is not available (status is not idle)

• 409: Scoter is offline

# End Rental
## Endpoint
```
PATCH /v1/rentals/{id}/end
```
## Description
Ends an active rental and calculates the final cost.
Also saves the trip history (movement positions) into the rental.

Flow:

	1.	Validates that the rental exists and belongs to the authenticated user

	2.	Sends a STOP command to the scooter via WebSocket

	3.	Sets endTime, extracts tripHistory, calculates base rental cost

	4.	Calculates final price via handelPrice(...)

	5.	Deducts the cost from the user’s credit

	6.	Stores the final cost in the rental

### Authentication
• Requires valid JWT

### Path Parameters
• id (required): Rental ID

### Example Usage
```
PATCH /v1/rentals/69792e06ae42c181b8d39274/end
Authorization: Bearer <token>
```

### Result
• 200: Returns updated rental with endTime, cost, tripHistory

### Error Responses
• 401: Unauthorized

• 403: Forbidden (rental does not belong to user)

• 402: Too little credits

• 404: Rental not found

• 404: User not found

• 409: Scoter is offline

# Delete Rental
## Endpoint
```
DELETE /v1/rentals/{id}
```
## Description
Deletes a rental by rental ID.

### Authentication
• Requires valid JWT

### Path Parameters
• id (required): Rental ID

### Example Usage
```
DELETE /v1/rentals/69792e06ae42c181b8d39274
Authorization: Bearer <token>
```

### Result
• 200: Rental deleted

### Success Response Example
```
{
  "message": "Rental deleted"
}
```

### Error Responses
• 401: Unauthorized

• 404: Rental not found

# Get Rental Duration (Minutes)
## Endpoint
```
GET /v1/rentals/{id}/duration
```
## Description
Returns the duration of a rental in minutes.
If the rental is not completed (no endTime), the duration may be 0 depending on model state.

### Authentication
• Requires valid JWT

### Path Parameters
• id (required): Rental ID

### Example Usage
```
GET /v1/rentals/69792e06ae42c181b8d39274/duration
Authorization: Bearer <token>
```

### Result
• 200: Returns duration in minutes

### Success Response Example
```
{
  "durationMinutes": 18
}
```

### Error Responses
• 401: Unauthorized

• 404: Rental not found

# Get Rentals For User
## Endpoint
```
GET /v1/rentals/user/{userId}
```
### Description
Returns all rentals for a specific user ID.

### Authentication
• Requires valid JWT

### Path Parameters
• userId (required): User ID

### Example Usage
```
GET /v1/rentals/user/64cfd2a91a23e91d8c1e1234
Authorization: Bearer <token>
```

### Result
• 200: Returns list of rentals for the user

### Error Responses
• 401: Unauthorized

• 404: No rentals found for this user

# Get Latest Rental For User
## Endpoint
```
GET /v1/rentals/user/{userId}/latest
```
## Description
Returns the most recent rental (sorted by startTime descending) for a specific user.

### Authentication
• Requires valid JWT

### Path Parameters
• userId (required): User ID

### Example Usage
```
GET /v1/rentals/user/64cfd2a91a23e91d8c1e1234/latest
Authorization: Bearer <token>
```

### Result
• 200: Returns the most recent rental

### Error Responses
• 401: Unauthorized

• 404: No rentals found for this user