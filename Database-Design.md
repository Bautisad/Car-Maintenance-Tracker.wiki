# Database Design

The database stores vehicle and maintenance information for the Car Maintenance Tracker application.

The first version focuses on the `Vehicle` table. Future versions will include users, maintenance records, reminders, and uploaded receipts.

## Initial Database Scope

The initial database design supports vehicle CRUD functionality.

## Vehicle Table

| Field | Type | Description |
|---|---|---|
| id | Long | Primary key |
| make | String | Vehicle manufacturer |
| model | String | Vehicle model |
| year | Integer | Vehicle year |
| mileage | Integer | Current mileage |
| vin | String | Vehicle identification number |
| licensePlate | String | Vehicle license plate |
| createdAt | Date/Time | When the vehicle record was created |
| updatedAt | Date/Time | When the vehicle record was last updated |

## Example Vehicle Record

| Field | Example |
|---|---|
| id | 1 |
| make | Dodge |
| model | Charger Scat Pack |
| year | 2019 |
| mileage | 65000 |
| vin | Example VIN |
| licensePlate | ABC123 |

## Planned MaintenanceRecord Table

Future versions will include a table for vehicle maintenance records.

| Field | Type | Description |
|---|---|---|
| id | Long | Primary key |
| vehicleId | Long | Foreign key connected to Vehicle |
| serviceType | String | Type of maintenance performed |
| description | String | Details about the maintenance |
| serviceDate | Date | Date the service was completed |
| mileageAtService | Integer | Vehicle mileage at the time of service |
| cost | Decimal | Service cost |
| shopName | String | Mechanic, shop, or service provider |
| notes | String | Additional notes |

## Planned User Table

Future versions may include user authentication.

| Field | Type | Description |
|---|---|---|
| id | Long | Primary key |
| firstName | String | User first name |
| lastName | String | User last name |
| email | String | User email |
| passwordHash | String | Hashed password |
| createdAt | Date/Time | Account creation date |

## Planned Reminder Table

Future versions may include reminders for upcoming maintenance.

| Field | Type | Description |
|---|---|---|
| id | Long | Primary key |
| vehicleId | Long | Foreign key connected to Vehicle |
| reminderType | String | Type of maintenance reminder |
| dueDate | Date | Date-based reminder |
| dueMileage | Integer | Mileage-based reminder |
| completed | Boolean | Whether the reminder has been completed |

## Database Relationships

The planned database relationships are:

```text
User 1 ---- many Vehicles
Vehicle 1 ---- many MaintenanceRecords
Vehicle 1 ---- many Reminders
```

## Entity Relationship Summary

| Entity | Relationship |
|---|---|
| User | Can own multiple vehicles |
| Vehicle | Can have multiple maintenance records |
| Vehicle | Can have multiple reminders |
| MaintenanceRecord | Belongs to one vehicle |
| Reminder | Belongs to one vehicle |

## Design Notes

The database is designed to start small and expand as new features are added. Vehicle management is the foundation of the application because maintenance records and reminders depend on a vehicle existing first.