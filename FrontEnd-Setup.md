
The frontend provides the user interface for the Car Maintenance Tracker application.

It is responsible for displaying vehicle data, collecting form input, and sending requests to the backend API.

## Frontend Responsibilities

The frontend handles:

- Vehicle list display
- Vehicle detail views
- Vehicle creation forms
- Vehicle editing forms
- Delete actions
- API calls to the backend
- User-facing error and loading states

## Suggested Frontend Structure

```text
frontend/
├── src/
│   ├── components/
│   │   ├── VehicleCard.jsx
│   │   ├── VehicleForm.jsx
│   │   └── VehicleList.jsx
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── Vehicles.jsx
│   │   └── VehicleDetails.jsx
│   ├── services/
│   │   └── vehicleService.js
│   ├── App.jsx
│   └── main.jsx
├── package.json
└── README.md
```

The exact structure may vary depending on the frontend framework setup.

## Main Components

### VehicleList

Displays all saved vehicles.

Responsibilities:

- Fetch vehicles from the backend
- Render a list of vehicle cards
- Show loading and error states

### VehicleCard

Displays a single vehicle summary.

Example displayed fields:

- Make
- Model
- Year
- Mileage
- License plate

### VehicleForm

Handles vehicle creation and editing.

Expected input fields:

- Make
- Model
- Year
- Mileage
- VIN
- License plate

## API Integration

The frontend communicates with the backend through REST API endpoints.

| Action | Method | Endpoint |
|---|---|---|
| Get all vehicles | GET | `/api/vehicles` |
| Get vehicle by ID | GET | `/api/vehicles/{id}` |
| Create vehicle | POST | `/api/vehicles` |
| Update vehicle | PUT | `/api/vehicles/{id}` |
| Delete vehicle | DELETE | `/api/vehicles/{id}` |

## Example API Service

```javascript
const API_BASE_URL = "http://localhost:8080/api/vehicles";

export async function getVehicles() {
  const response = await fetch(API_BASE_URL);

  if (!response.ok) {
    throw new Error("Failed to fetch vehicles");
  }

  return response.json();
}

export async function createVehicle(vehicle) {
  const response = await fetch(API_BASE_URL, {
    method: "POST",
    headers: {
      "Content-Type": "application/json"
    },
    body: JSON.stringify(vehicle)
  });

  if (!response.ok) {
    throw new Error("Failed to create vehicle");
  }

  return response.json();
}
```

## Frontend Development Commands

Install dependencies:

```bash
npm install
```

Run development server:

```bash
npm run dev
```

Build for production:

```bash
npm run build
```

## Frontend Goals

The frontend should be:

- Simple to navigate
- Easy to read
- Responsive on different screen sizes
- Clear when actions succeed or fail
- Connected cleanly to the backend API