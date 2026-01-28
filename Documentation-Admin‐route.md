# Update User (Admin only)

## Endpoint
```
PUT /users/{id}
```

## Description

Updates an existing user. This endpoint is restricted to administrators and does not allow updating password-related fields.

## Authentication
- Requires a valid authenticated session
- Requires admin role

## Path Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| id | string | Yes | The unique ID of the user to update |

## Request Body

Content-Type: application/json

Only the following fields are allowed:

| Field | Type | Description |
|------|------|-------------|
| firstName | string | User’s first name |
| lastName | string | User’s last name |
| email | string | User’s email address |
| role | string | User role (e.g. user, admin) |

## Forbidden Fields

Including any of the following fields will return 403 Forbidden:

- password
- salt

## Example Request
```
PUT /users/64cfd2a91a23e91d8c1e1234
Content-Type: application/json
Authorization: Bearer 

{
    “firstName”: “John”,
    “lastName”: “Doe”,
    “email”: “john.doe@example.com”,
    “role”: “admin”
}
```

## Responses

### 200 OK
```
{
    “_id”: “64cfd2a91a23e91d8c1e1234”,
    “firstName”: “John”,
    “lastName”: “Doe”,
    “email”: “john.doe@example.com”,
    “role”: “admin”,
    “createdAt”: “2026-01-10T10:15:30.000Z”,
    “updatedAt”: “2026-01-28T14:22:11.000Z”
}
```

### 400 Bad Request
```
{
    “error”: “Validation failed”
}
```

### 403 Forbidden
```
{
    “error”: “Forbidden: password or salt cannot be updated via this endpoint”
}
```

### 404 Not Found
```
{
    “error”: “User not found”
}
```

### 401 Unauthorized
```
{
    “message”: “Missing auth token”
}
```
