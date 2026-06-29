# User Stories

This page describes the main user stories for the Car Maintenance Tracker application.

User stories help define the application from the user's perspective.

## Vehicle Management

### Add Vehicle

As a user, I want to add a vehicle so that I can begin tracking maintenance for it.

Acceptance criteria:

- The user can enter vehicle information.
- The user can save the vehicle.
- The saved vehicle appears in the vehicle list.

### View Vehicles

As a user, I want to view all of my saved vehicles so that I can see what vehicles I am tracking.

Acceptance criteria:

- The user can see a list of vehicles.
- Each vehicle displays basic information.
- The user can select a vehicle to view more details.

### View Vehicle Details

As a user, I want to view details for a specific vehicle so that I can review its information.

Acceptance criteria:

- The user can open a vehicle detail page.
- The page displays make, model, year, mileage, VIN, and license plate.
- The page provides options to edit or delete the vehicle.

### Update Vehicle

As a user, I want to update vehicle information so that the record stays accurate.

Acceptance criteria:

- The user can edit vehicle details.
- The user can save changes.
- The updated information appears after saving.

### Delete Vehicle

As a user, I want to delete a vehicle so that I can remove vehicles I no longer own or track.

Acceptance criteria:

- The user can delete a vehicle.
- The deleted vehicle no longer appears in the vehicle list.
- The application prevents accidental deletion when possible.

## Maintenance Tracking

### Add Maintenance Record

As a user, I want to add a maintenance record so that I can track completed service work.

Acceptance criteria:

- The user can select a vehicle.
- The user can enter the service type, date, mileage, cost, and notes.
- The record is saved under the selected vehicle.

### View Service History

As a user, I want to view a vehicle's service history so that I can review past maintenance.

Acceptance criteria:

- The user can open a vehicle's maintenance history.
- Records are displayed in a clear list.
- Records include service date, mileage, and service type.

### Edit Maintenance Record

As a user, I want to edit a maintenance record so that I can correct mistakes or update details.

Acceptance criteria:

- The user can select an existing maintenance record.
- The user can update the record.
- The updated information is saved.

### Delete Maintenance Record

As a user, I want to delete a maintenance record so that I can remove incorrect or duplicate entries.

Acceptance criteria:

- The user can delete a record.
- The record is removed from the vehicle's service history.

## Reminders

### Create Maintenance Reminder

As a user, I want to create maintenance reminders so that I know when service is due.

Acceptance criteria:

- The user can create a date-based reminder.
- The user can create a mileage-based reminder.
- The reminder is connected to a vehicle.

### View Upcoming Maintenance

As a user, I want to view upcoming maintenance so that I can plan future service.

Acceptance criteria:

- The dashboard shows upcoming reminders.
- Reminders display due dates or due mileage.
- Completed reminders can be marked as done.

## User Accounts

### Create Account

As a user, I want to create an account so that my vehicle data is saved privately.

Acceptance criteria:

- The user can register with an email and password.
- The account is saved securely.
- The user can log in after registration.

### Login

As a user, I want to log in so that I can access my saved vehicles.

Acceptance criteria:

- The user can enter login credentials.
- The system validates the credentials.
- The user can access their vehicle data after logging in.

## Priority

| Priority | Feature |
|---|---|
| High | Vehicle CRUD |
| High | Backend API |
| High | Frontend vehicle pages |
| Medium | Maintenance records |
| Medium | Service history |
| Medium | Reminders |
| Low | Receipt uploads |
| Low | Advanced dashboard analytics |