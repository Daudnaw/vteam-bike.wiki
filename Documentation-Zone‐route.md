# Get All Zones
## Endpoint
```
GET /v1/zones
```

## Description
Retrieves all zones from the database.

### Authentication
• Requires valid JWT

### Example Usage
```
GET /v1/zones
Authorization: Bearer <token>
```

### Result
• 200: Returns array of zones

### Error Responses
• 401: Unauthorized

# Get Zones By Zone Type
## Endpoint
```
GET /v1/zones/zonetype/{zoneType}
```

## Description
Retrieves all zones matching the specified zone type.
Allowed zoneType values:

• parking

• speed_limit

• no_go

• city

• charge_station

• custom

### Authentication
• Requires valid JWT

### Path Parameters
• zoneType (required): Zone type to filter by

### Example Usage
```
GET /v1/zones/zonetype/parking
Authorization: Bearer <token>
```

### Result
• 200: Returns array of zones matching the type

### Error Responses
• 400: Invalid zone type

• 401: Unauthorized

• 403: Forbidden (admin required)

# Get Zone By ID
## Endpoint
```
GET /v1/zones/{id}
```

## Description
Retrieves a single zone by its ID.

### Authentication
• Requires valid JWT

### Path Parameters
• id (required): Zone ID

### Example Usage
```
GET /v1/zones/65b1c2d3e4f5a6b7c8d9e111
Authorization: Bearer <admin-token>
```

### Result
• 200: Returns zone object

### Error Responses
• 401: Unauthorized

• 403: Forbidden (admin required)

• 404: Zone not found

# Create Zone (Admin only)
## Endpoint
```
POST /v1/zones
```

## Description
Creates a new zone.
Required fields:

• name

• type

• zoneType

Zone geometry rules:

• If type = polygon, area must exist and contain at least 3 coordinates

• If type = circle, center and radius must be provided

### Authentication
• Requires valid JWT

• Admin role required

### Request Body
• name (required): Name of the zone

• type (required): circle or polygon

• zoneType (required): parking, speed_limit, no_go, city, charge_station, custom

• active (optional): boolean (default false)

For polygon zones:
• area (required): Array of coordinates [[lat, lng], ...] (at least 3 points)

For circle zones:
• center (required): [lat, lng]

• radius (required): Radius in meters (> 0)

Optional:
• maxSpeed (optional): Max allowed speed inside the zone (used for e.g. speed_limit zones)

### Example Usage (Polygon zone)
```
POST /v1/zones
Authorization: Bearer <admin-token>
Content-Type: application/json

{
  "name": "No-go area - Central",
  "type": "polygon",
  "zoneType": "no_go",
  "active": true,
  "area": [
    [59.332, 18.064],
    [59.333, 18.066],
    [59.331, 18.067]
  ]
}
```

### Example Usage (Circle zone)
```
POST /v1/zones
Authorization: Bearer <admin-token>
Content-Type: application/json

{
  "name": "Parking zone - Station",
  "type": "circle",
  "zoneType": "parking",
  "active": true,
  "center": [59.332, 18.064],
  "radius": 120
}
```

### Result
• 201: Returns created zone object

### Error Responses
• 400: name, type and zoneType are required

• 400: Validation error (e.g. polygon needs at least 3 coordinates, circle needs center/radius)

• 401: Unauthorized

• 403: Forbidden (admin required)

# Update Zone (Admin only)
## Endpoint
```
PUT /v1/zones/{id}
```

## Description
Updates an existing zone by ID using findById → set → save, ensuring pre("save") validation runs.

Zone geometry rules:

• If type = polygon, area must contain at least 3 coordinates and circle fields are removed

• If type = circle, center must be [lat, lng] and radius must be > 0 and polygon fields are removed

### Authentication
• Requires valid JWT

• Admin role required

### Path Parameters
• id (required): Zone ID

### Request Body
Any updatable zone fields:

• name

• active

• zoneType

• maxSpeed

• type + geometry fields (area or center + radius)

### Example Usage (Activate zone)
```
PUT /v1/zones/65b1c2d3e4f5a6b7c8d9e111
Authorization: Bearer <admin-token>
Content-Type: application/json

{
  "active": true
}
```
### Example Usage (Update speed limit)
```
PUT /v1/zones/65b1c2d3e4f5a6b7c8d9e222
Authorization: Bearer <admin-token>
Content-Type: application/json

{
  "zoneType": "speed_limit",
  "maxSpeed": 15
}
```

### Result
• 200: Returns updated zone object

### Error Responses
• 401: Unauthorized

• 403: Forbidden (admin required)

• 404: Zone not found

• 400: Validation error

# Delete Zone (Admin only)
## Endpoint
```
DELETE /v1/zones/{id}
```

## Description
Deletes a zone by ID.

### Authentication
• Requires valid JWT

• Admin role required

### Path Parameters
• id (required): Zone ID

### Example Usage
```
DELETE /v1/zones/65b1c2d3e4f5a6b7c8d9e111
Authorization: Bearer <admin-token>
```

### Result
• 200: Returns deleted zone object

### Error Responses
• 401: Unauthorized

• 403: Forbidden (admin required)

• 404: Zone not found