The backend is built with Spring Boot and provides the REST API for the Car Maintenance Tracker application.

The backend is responsible for handling vehicle data, processing API requests, connecting to the database, and returning structured responses to the frontend.

## Backend Responsibilities

The backend handles:

- Vehicle CRUD operations
- Database persistence
- Request validation
- API routing
- Error handling
- Business logic

## Suggested Backend Structure

```text
backend/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/maintenance/
│   │   │       ├── MaintenanceApplication.java
│   │   │       ├── vehicle/
│   │   │       │   ├── Vehicle.java
│   │   │       │   ├── VehicleController.java
│   │   │       │   ├── VehicleRepository.java
│   │   │       │   └── VehicleService.java
│   │   │       └── maintenance/
│   │   │           ├── MaintenanceRecord.java
│   │   │           ├── MaintenanceRecordController.java
│   │   │           ├── MaintenanceRecordRepository.java
│   │   │           └── MaintenanceRecordService.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
├── pom.xml
└── README.md
```

## Backend Layers

| Layer | Purpose |
|---|---|
| Controller | Handles HTTP requests and responses |
| Service | Contains business logic |
| Repository | Communicates with the database |
| Entity | Represents database tables |

## Vehicle Entity

The `Vehicle` entity stores information about a vehicle.

Suggested fields:

| Field | Type | Description |
|---|---|---|
| id | Long | Primary key |
| make | String | Vehicle manufacturer |
| model | String | Vehicle model |
| year | Integer | Vehicle year |
| mileage | Integer | Current mileage |
| vin | String | Vehicle identification number |
| licensePlate | String | Vehicle license plate |
| createdAt | LocalDateTime | Date created |
| updatedAt | LocalDateTime | Date last updated |

## Vehicle Repository

The repository is responsible for database access.

```java
public interface VehicleRepository extends JpaRepository<Vehicle, Long> {
}
```

## Vehicle Controller

The controller exposes vehicle endpoints to the frontend.

Base route:

```text
/api/vehicles
```

Expected endpoints:

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/vehicles` | Get all vehicles |
| GET | `/api/vehicles/{id}` | Get a vehicle by ID |
| POST | `/api/vehicles` | Create a vehicle |
| PUT | `/api/vehicles/{id}` | Update a vehicle |
| DELETE | `/api/vehicles/{id}` | Delete a vehicle |

## Application Properties

Database settings are configured in:

```text
src/main/resources/application.properties
```

Example:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/car_maintenance_tracker
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
```

Update the database URL, username, and password based on the local database being used.

## Running the Backend

```bash
mvn spring-boot:run
```

The backend should run at:

```text
http://localhost:8080
```

## Backend Development Goals

The backend should provide:

- Clean REST endpoints
- Clear response codes
- Reliable database operations
- Simple error handling
- Testable service logic