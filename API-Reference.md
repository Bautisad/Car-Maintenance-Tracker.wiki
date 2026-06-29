# API Reference

This page documents the backend REST API for the Car Maintenance Tracker application.

The current API focuses on vehicle management.

## Base URL

For local development:

```text
http://localhost:8080
```

Base API route:

```text
/api
```

## Vehicle Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/vehicles` | Get all vehicles |
| GET | `/api/vehicles/{id}` | Get one vehicle by ID |
| POST | `/api/vehicles` | Create a new vehicle |
| PUT | `/api/vehicles/{id}` | Update an existing vehicle |
| DELETE | `/api/vehicles/{id}` | Delete a vehicle |

---

## Get All Vehicles

```http
GET /api/vehicles
```

### Description

Returns all vehicle records.

### Example Response

```json
[
  {
    "id": 1,
    "make": "Dodge",
    "model": "Charger Scat Pack",
    "year": 2019,
    "mileage": 65000,
    "vin": "example-vin",
    "licensePlate": "ABC123"
  }
]
```

---

## Get Vehicle by ID

```http
GET /api/vehicles/{id}
```

### Description

Returns a single vehicle by its ID.

### Example Request

```http
GET /api/vehicles/1
```

### Example Response

```json
{
  "id": 1,
  "make": "Dodge",
  "model": "Charger Scat Pack",
  "year": 2019,
  "mileage": 65000,
  "vin": "example-vin",
  "licensePlate": "ABC123"
}
```

---

## Create Vehicle

```http
POST /api/vehicles
```

### Description

Creates a new vehicle record.

### Example Request Body

```json
{
  "make": "Dodge",
  "model": "Charger Scat Pack",
  "year": 2019,
  "mileage": 65000,
  "vin": "example-vin",
  "licensePlate": "ABC123"
}
```

### Example Response

```json
{
  "id": 1,
  "make": "Dodge",
  "model": "Charger Scat Pack",
  "year": 2019,
  "mileage": 65000,
  "vin": "example-vin",
  "licensePlate": "ABC123"
}
```

---

## Update Vehicle

```http
PUT /api/vehicles/{id}
```

### Description

Updates an existing vehicle record.

### Example Request

```http
PUT /api/vehicles/1
```

### Example Request Body

```json
{
  "make": "Dodge",
  "model": "Charger Scat Pack",
  "year": 2019,
  "mileage": 67000,
  "vin": "example-vin",
  "licensePlate": "ABC123"
}
```

### Example Response

```json
{
  "id": 1,
  "make": "Dodge",
  "model": "Charger Scat Pack",
  "year": 2019,
  "mileage": 67000,
  "vin": "example-vin",
  "licensePlate": "ABC123"
}
```

---

## Delete Vehicle

```http
DELETE /api/vehicles/{id}
```

### Description

Deletes a vehicle by ID.

### Example Request

```http
DELETE /api/vehicles/1
```

### Example Response

```text
204 No Content
```

---

## Expected Status Codes

| Status Code | Meaning |
|---|---|
| 200 OK | Request succeeded |
| 201 Created | New vehicle created |
| 204 No Content | Vehicle deleted successfully |
| 400 Bad Request | Invalid request body |
| 404 Not Found | Vehicle not found |
| 500 Internal Server Error | Unexpected backend error |

## Planned API Expansion

Future API versions may include:

| Feature | Endpoint |
|---|---|
| Maintenance records | `/api/vehicles/{vehicleId}/maintenance-records` |
| Reminders | `/api/vehicles/{vehicleId}/reminders` |
| User accounts | `/api/users` |
| Authentication | `/api/auth` |