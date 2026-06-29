This page documents the planned object-oriented design for the Car Maintenance Tracker application.

The design separates the application into frontend-facing API controllers, backend service logic, database repositories, and entity models.

## Class Diagram

```mermaid
classDiagram
    class Vehicle {
        -Long id
        -String make
        -String model
        -Integer year
        -Integer mileage
        -String vin
        -String licensePlate
        -LocalDateTime createdAt
        -LocalDateTime updatedAt
    }

    class MaintenanceRecord {
        -Long id
        -String serviceType
        -String description
        -LocalDate serviceDate
        -Integer mileageAtService
        -Double cost
        -String shopName
        -String notes
    }

    class Reminder {
        -Long id
        -String reminderType
        -LocalDate dueDate
        -Integer dueMileage
        -Boolean completed
    }

    class User {
        -Long id
        -String firstName
        -String lastName
        -String email
        -String passwordHash
    }

    class VehicleController {
        +getAllVehicles()
        +getVehicleById(Long id)
        +createVehicle(Vehicle vehicle)
        +updateVehicle(Long id, Vehicle vehicle)
        +deleteVehicle(Long id)
    }

    class VehicleService {
        +findAll()
        +findById(Long id)
        +create(Vehicle vehicle)
        +update(Long id, Vehicle vehicle)
        +delete(Long id)
    }

    class VehicleRepository {
        +findAll()
        +findById(Long id)
        +save(Vehicle vehicle)
        +deleteById(Long id)
    }

    User "1" --> "*" Vehicle
    Vehicle "1" --> "*" MaintenanceRecord
    Vehicle "1" --> "*" Reminder
    VehicleController --> VehicleService
    VehicleService --> VehicleRepository
    VehicleRepository --> Vehicle
```

## Design Explanation

The backend follows a layered architecture.

| Layer | Responsibility |
|---|---|
| Controller | Receives HTTP requests and sends HTTP responses |
| Service | Handles business logic |
| Repository | Handles database operations |
| Entity | Represents database tables |

## Current Implementation Focus

The first implementation focuses on the `Vehicle` entity and vehicle CRUD endpoints.

## Planned Expansion

Future versions will add:

- `MaintenanceRecord`
- `Reminder`
- `User`
- Authentication
- User-specific vehicle ownership
- Receipt upload support