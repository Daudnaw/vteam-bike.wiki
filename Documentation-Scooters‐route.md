# Get Scooter By ID
## Endpoint
```
GET /v1/scooters/{id}
```
## Description
Returns a scooter by scooter ID.

### Path Parameters
• id (required): Scooter ID

### Example Usage
```
GET /v1/scooters/65b1c2d3e4f5a6b7c8d9e000
```

### Result
• 200: Returns scooter object

### Error Responses
• 404: Scooter not found (if invalid ID or missing document)

# Get All Scooters
## Endpoint
```
GET /v1/scooters
```

## Description
Returns a list of all scooters.

### Example Usage
```
GET /v1/scooters
```

### Result
• 200: Returns array of scooters

### Error Responses
• 500: Server error

# Create Scooter (Admin only)
## Endpoint
```
POST /v1/scooters
```

## Description
Creates a new scooter (admin only).
Also creates a matching Location document for the scooter:

• Location.scooterId is set to the new scooter ID

• Location.lat and Location.lng are initialized from the scooter coordinates

• Location.history starts empty

### Authentication
• Requires valid JWT
• Admin role required

### Request Body
• battery: Battery percentage (0..100)

• lat: Latitude (-90..90)

• lon: Longitude (-180..180)

• status: idle, driving, or offline

### Example Usage
```
POST /v1/scooters
Authorization: Bearer <admin-token>
Content-Type: application/json

{
  "battery": 95,
  "lat": 59.332,
  "lon": 18.064,
  "status": "idle"
}
```

### Result
• 201: Returns created scooter object

### Error Responses
• 401: Unauthorized

• 403: Admins only

• 400: Validation error

# Update Scooter (Admin only)
## Endpoint
```
PUT /v1/scooters/{id}
```

## Description
Updates a scooter by ID (admin only).
Uses request body fields directly as update payload.

Important invariant (model behavior):
• If status is set to anything other than driving, the backend will force speedKmh to 0.

### Authentication
• Requires valid JWT

• Admin role required

### Path Parameters
• id (required): Scooter ID

### Request Body
Any updatable scooter fields, for example:
• battery

• lat

• lon

• speedKmh

• status

• lastSeenAt

### Example Usage
```
PUT /v1/scooters/65b1c2d3e4f5a6b7c8d9e000
Authorization: Bearer <admin-token>
Content-Type: application/json

{
  "status": "offline"
}
```

### Result
• 200: Returns updated scooter object

### Error Responses
• 401: Unauthorized

• 403: Admins only

• 404: scooter not found

• 400: Validation error

# Delete Scooter (Admin only)
## Endpoint
```
DELETE /v1/scooters/{id}
```

## Description
Deletes a scooter by ID (admin only).
Returns the deleted scooter object.

### Authentication
• Requires valid JWT

• Admin role required

### Path Parameters
• id (required): Scooter ID

### Example Usage
```
DELETE /v1/scooters/65b1c2d3e4f5a6b7c8d9e000
Authorization: Bearer <admin-token>
```

### Result
• 200: Returns deleted scooter object

### Error Responses
• 401: Unauthorized

• 403: Admins only

• 404: scooter not found

