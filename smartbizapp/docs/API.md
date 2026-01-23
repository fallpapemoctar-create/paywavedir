# SmartBizApp API Documentation

## Overview

SmartBizApp provides a RESTful API for managing business operations.

## Base URL

```
http://localhost:3000
```

## Endpoints

### Health Check

**GET** `/api/health`

Returns the health status of the application.

**Response:**
```json
{
  "status": "healthy",
  "timestamp": "2026-01-23T21:28:00.000Z"
}
```

### Application Info

**GET** `/api/info`

Returns information about the application.

**Response:**
```json
{
  "name": "SmartBizApp",
  "description": "A modern business application",
  "features": [
    "Business operations management",
    "User authentication",
    "Data analytics",
    "RESTful API"
  ]
}
```

### Root

**GET** `/`

Returns a welcome message and API status.

**Response:**
```json
{
  "message": "Welcome to SmartBizApp API",
  "version": "1.0.0",
  "status": "active"
}
```

## Error Handling

All endpoints return appropriate HTTP status codes:

- `200 OK` - Successful request
- `400 Bad Request` - Invalid request parameters
- `404 Not Found` - Resource not found
- `500 Internal Server Error` - Server error

## Authentication

(To be implemented in future versions)

## Rate Limiting

(To be implemented in future versions)
