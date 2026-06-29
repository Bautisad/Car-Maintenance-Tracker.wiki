# Getting Started

This guide explains how to run the Car Maintenance Tracker project locally.

The project contains a frontend application and a backend application. Both must be running for the full application to work.

## Prerequisites

Install the following tools before running the project:

| Tool | Purpose |
|---|---|
| Git | Clone and manage the repository |
| Java | Run the Spring Boot backend |
| Maven | Build and run the backend |
| Node.js | Run the frontend development server |
| npm | Install frontend dependencies |
| SQL database | Store application data |

## Clone the Repository

```bash
git clone https://github.com/Bautisad/Car-Maintenance-Tracker.git
cd Car-Maintenance-Tracker
```

## Project Structure

```text
Car-Maintenance-Tracker/
├── backend/
├── frontend/
├── README.md
└── .gitignore
```

## Running the Backend

Open a terminal and run:

```bash
cd backend
mvn spring-boot:run
```

For Windows using Git Bash or PowerShell, use:

```bash
cd backend
./mvnw spring-boot:run
```

or:

```bash
cd backend
mvnw.cmd spring-boot:run
```

The backend should start at:

```text
http://localhost:8080
```

## Running the Frontend

Open a second terminal and run:

```bash
cd frontend
npm install
npm run dev
```

The frontend should start at:

```text
http://localhost:3000
```

## Local Development URLs

| Application | URL |
|---|---|
| Frontend | http://localhost:3000 |
| Backend | http://localhost:8080 |

## Common Setup Issues

### Backend datasource error

A common Spring Boot error is:

```text
Failed to configure a DataSource: 'url' attribute is not specified
```

This means the backend is trying to connect to a database, but the database settings are missing.

To fix this, configure the database connection in:

```text
backend/src/main/resources/application.properties
```

Example format:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/car_maintenance_tracker
spring.datasource.username=root
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

Use the database settings that match your local environment.

## Verifying the Application

After both applications are running:

1. Open the frontend in the browser.
2. Confirm the page loads.
3. Start the backend.
4. Test the vehicle API endpoints.
5. Confirm frontend requests are reaching the backend.