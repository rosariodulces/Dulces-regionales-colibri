# API Specification

This document outlines the API endpoints for the Legacy Builder application.

## Authentication API

### `POST /api/auth/register`

Registers a new user.

**Request Body:**

```json
{
  "email": "user@example.com",
  "password": "password123",
  "firstName": "John",
  "lastName": "Doe"
}
```

**Response:**

```json
{
  "message": "User created successfully"
}
```

### `POST /api/auth/login`

Logs in an existing user.

**Request Body:**

```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

**Response:**

```json
{
  "token": "your_jwt_token"
}
```

## Profile API

These endpoints require authentication. The JWT must be included in the `Authorization` header as a Bearer token.

### `GET /api/profile/me`

Retrieves the authenticated user's profile.

**Response:**

```json
{
  "_id": "user_id",
  "email": "user@example.com",
  "firstName": "John",
  "lastName": "Doe",
  // ... other profile fields
}
```

### `PUT /api/profile/me`

Updates the authenticated user's profile.

**Request Body:**

```json
{
  "bio": "An updated bio.",
  "desiredNumberOfChildren": 3
  // ... other updatable fields
}
```

**Response:**

The updated user object.

### `DELETE /api/profile/me`

Deletes the authenticated user's profile.

**Response:**

The deleted user object.
