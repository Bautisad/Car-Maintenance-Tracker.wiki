
This page outlines the testing strategy for the Car Maintenance Tracker application.

Testing is used to confirm that the frontend, backend, and database work correctly together.

## Testing Goals

The main testing goals are to verify that:

- Vehicle data can be created, read, updated, and deleted.
- Backend API endpoints return correct responses.
- Frontend pages display correct data.
- Form input is handled correctly.
- Invalid requests are handled safely.
- The database stores and updates records correctly.

## Backend Testing

Backend tests should verify the vehicle API and database behavior.

### Vehicle API Tests

| Test Case | Expected Result |
|---|---|
| Get all vehicles | Returns a list of vehicles |
| Get vehicle by valid ID | Returns the matching vehicle |
| Get vehicle by invalid ID | Returns 404 Not Found |
| Create valid vehicle | Saves and returns the new vehicle |
| Create invalid vehicle | Returns 400 Bad Request |
| Update valid vehicle | Updates and returns the vehicle |
| Update invalid vehicle ID | Returns 404 Not Found |
| Delete valid vehicle | Deletes the vehicle |
| Delete invalid vehicle ID | Returns 404 Not Found |

## Example Manual API Test Flow

Use Postman, curl, or another API testing tool.

### 1. Create a Vehicle

```http
POST /api/vehicles
```

Request body:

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

Expected result:

```text
201 Created
```

### 2. Get All Vehicles

```http
GET /api/vehicles
```

Expected result:

```text
200 OK
```

The response should include the vehicle that was created.

### 3. Update Vehicle Mileage

```http
PUT /api/vehicles/1
```

Request body:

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

Expected result:

```text
200 OK
```

### 4. Delete Vehicle

```http
DELETE /api/vehicles/1
```

Expected result:

```text
204 No Content
```

### 5. Confirm Deletion

```http
GET /api/vehicles/1
```

Expected result:

```text
404 Not Found
```

## Frontend Testing

Frontend testing should verify that the user interface behaves correctly.

### Frontend Test Cases

| Test Case | Expected Result |
|---|---|
| Vehicle list loads | Vehicles appear on the page |
| Vehicle form submits | New vehicle is created |
| Form validation works | Invalid input is not submitted |
| Edit button works | Vehicle information can be updated |
| Delete button works | Vehicle is removed from the list |
| API error occurs | Error message is displayed |
| Backend is offline | User sees a clear failure message |

## Integration Testing

Integration testing verifies that the frontend and backend work together.

### Integration Test Flow

1. Start the backend.
2. Start the frontend.
3. Add a vehicle from the frontend form.
4. Confirm the vehicle appears in the frontend list.
5. Confirm the vehicle exists in the backend database.
6. Update the vehicle from the frontend.
7. Confirm the backend data changes.
8. Delete the vehicle.
9. Confirm the vehicle no longer appears.

## Database Testing

Database testing should confirm that records are stored correctly.

Test cases:

- Vehicle records are saved.
- Vehicle IDs are generated.
- Vehicle fields are updated.
- Deleted vehicles are removed.
- Required fields are enforced.
- Invalid data does not break the application.

## Future Testing

Future versions should include:

- Unit tests for service classes
- Controller tests for API routes
- Repository tests for database queries
- Frontend component tests
- End-to-end tests
- Authentication tests
- Maintenance record tests
- Reminder tests

## Manual Testing Checklist

Before marking a feature complete, verify:

- [ ] Backend starts without errors
- [ ] Frontend starts without errors
- [ ] Database connection works
- [ ] API endpoints respond correctly
- [ ] Frontend can communicate with backend
- [ ] Vehicle creation works
- [ ] Vehicle list displays records
- [ ] Vehicle update works
- [ ] Vehicle deletion works
- [ ] Errors are handled clearly