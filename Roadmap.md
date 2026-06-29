
This roadmap outlines the planned development phases for Car Maintenance Tracker.

The project is being built in stages so that each major feature can be designed, implemented, tested, and documented clearly.

## Phase 1: Project Setup

Goal: Establish the full-stack project structure.

Tasks:

- Create GitHub repository
- Create frontend folder
- Create backend folder
- Set up Git version control
- Add README documentation
- Create GitHub Wiki
- Confirm frontend and backend can run locally

Status:

```text
In Progress
```

## Phase 2: Backend Vehicle CRUD

Goal: Build the backend foundation for managing vehicles.

Tasks:

- Create Vehicle entity
- Create Vehicle repository
- Create Vehicle controller
- Add vehicle CRUD endpoints
- Configure database connection
- Test endpoints with Postman or curl
- Handle invalid vehicle IDs
- Handle invalid request data

Expected endpoints:

```text
GET    /api/vehicles
GET    /api/vehicles/{id}
POST   /api/vehicles
PUT    /api/vehicles/{id}
DELETE /api/vehicles/{id}
```

Status:

```text
Planned
```

## Phase 3: Frontend Vehicle Management

Goal: Build the user interface for vehicle CRUD operations.

Tasks:

- Create vehicle list page
- Create vehicle form component
- Create vehicle detail page
- Add edit functionality
- Add delete functionality
- Connect frontend to backend API
- Add loading states
- Add error messages

Status:

```text
Planned
```

## Phase 4: Maintenance Records

Goal: Allow users to track completed service work.

Tasks:

- Create MaintenanceRecord entity
- Connect maintenance records to vehicles
- Create maintenance record API endpoints
- Build maintenance form
- Display service history for each vehicle
- Allow users to edit and delete records

Planned fields:

```text
serviceType
description
serviceDate
mileageAtService
cost
shopName
notes
```

Status:

```text
Planned
```

## Phase 5: Dashboard

Goal: Provide users with a summary of their vehicle maintenance information.

Tasks:

- Show total vehicles
- Show recent maintenance records
- Show upcoming reminders
- Show vehicles with high mileage
- Improve navigation between pages

Status:

```text
Planned
```

## Phase 6: Reminders

Goal: Help users plan future vehicle maintenance.

Tasks:

- Create reminder model
- Add date-based reminders
- Add mileage-based reminders
- Show upcoming maintenance
- Mark reminders as complete
- Connect reminders to vehicles

Examples:

- Oil change reminder
- Tire rotation reminder
- Brake inspection reminder
- Registration renewal reminder

Status:

```text
Planned
```

## Phase 7: Authentication

Goal: Allow users to create accounts and access private vehicle data.

Tasks:

- Create User entity
- Add registration
- Add login
- Hash passwords
- Protect API endpoints
- Connect vehicles to user accounts

Status:

```text
Future
```

## Phase 8: Receipt Uploads

Goal: Allow users to store service receipts with maintenance records.

Tasks:

- Add file upload support
- Connect receipts to maintenance records
- Store receipt metadata
- Display uploaded receipts
- Support image or PDF files

Status:

```text
Future
```

## Phase 9: Polish and Deployment

Goal: Prepare the application for public viewing.

Tasks:

- Improve frontend styling
- Add responsive layout
- Improve error messages
- Add production configuration
- Add deployment instructions
- Add screenshots to README and Wiki
- Review code organization
- Clean up unused files

Status:

```text
Future
```

## Long-Term Ideas

Potential future improvements:

- Email reminders
- Mobile-friendly dashboard
- Search and filter maintenance history
- Export maintenance records as CSV
- Maintenance cost tracking
- Vehicle-specific analytics
- Dark mode
- Admin dashboard