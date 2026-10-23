# ✈️ Destino – Travel Planner

Destino is a full-stack travel planning web application designed to help users organize trips, explore destinations, and manage their travel activities in one place. The application combines a React and TypeScript frontend with a Node.js and Express backend, using MySQL for persistent data storage.

## 📌 Project Overview

Planning a trip involves coordinating destinations, travel dates, budgets, transportation, accommodation, restaurants, and activities. Destino aims to simplify this process by providing a centralized platform where users can plan trips, organize activities, and access useful destination information.

The application also integrates external travel and weather data services to provide additional information about destinations, nearby places, and estimated travel distances and times.

## ✨ Features

### 👤 User Authentication

- User registration and login.
- JWT-based authentication.
- Password hashing using bcrypt.
- Password reset functionality.
- Separate administrator login.

### 🗺️ Trip Management

- Create and save trips.
- Specify destinations and travel dates.
- Set a travel budget.
- Select transportation preferences.
- View previously created trips.
- Delete trips when they are no longer needed.

### 📍 Destination Information

- Retrieve geographical coordinates for destinations.
- Calculate distances using geographical coordinates.
- Estimate travel duration based on transportation mode.
- Retrieve current weather information.
- Discover nearby hotels, restaurants, and tourist attractions.

### 📅 Activity Management

- Add activities to a trip.
- Record activity dates and times.
- Store activity locations and notes.
- Track estimated activity costs.
- View, edit, and delete activities.

### 🧑‍💼 Administration

- Administrator authentication.
- Dashboard statistics for users, trips, and activities.
- User management.
- Destination management.
- Hotel management.
- Restaurant management.
- Tourist attraction management.

### 🌦️ External API Integration

- **OpenTripMap:** Destination geocoding and nearby-place discovery.
- **Open-Meteo:** Current weather information.
- **Axios:** HTTP requests to external services and APIs.

## 🛠️ Technology Stack

| Component | Technologies |
|---|---|
| Frontend | React, TypeScript |
| Frontend tooling | Vite |
| Styling | Tailwind CSS |
| UI components | Radix UI, Lucide React |
| Routing | React Router |
| Data fetching | TanStack Query, Axios |
| Backend | Node.js, Express.js |
| Database | MySQL |
| Database query builder | Knex.js |
| Authentication | JSON Web Tokens (JWT) |
| Password security | bcrypt / bcryptjs |
| External data | OpenTripMap, Open-Meteo |

## 🏗️ Project Structure

```text
destino-travel-planner/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   │   ├── auth/
│   │   │   └── admin/
│   │   ├── App.tsx
│   │   └── ...
│   ├── package.json
│   └── vite.config.ts
│
├── backend/
│   ├── server.js
│   ├── db.js
│   └── package.json
│
└── LICENCE
```

*This is a simplified overview of the main application components. Refer to the repository for the complete directory structure.*

## 🚀 Getting Started

### Prerequisites

Install the following tools:

- [Node.js](https://nodejs.org/)
- npm
- [MySQL Community Server](https://dev.mysql.com/downloads/mysql/)
- [Git](https://git-scm.com/)

### 1. Clone the repository

```bash
git clone https://github.com/abhayvijayan/destino-travel-planner.git
cd destino-travel-planner
```

### 2. Configure the database

Create a MySQL database named `travel_planner`:

```sql
CREATE DATABASE travel_planner;
```

Configure the database connection using environment variables in the backend.

The application expects database tables for user credentials, trips, activities, and administrator accounts. Ensure the required tables and columns exist before starting the application.

### 3. Configure environment variables

Create a `.env` file inside the `backend` directory:

```env
PORT=5000
DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=travel_planner
JWT_SECRET=replace_with_a_strong_random_secret
FRONTEND_URL=http://localhost:8080
OPENTRIPMAP_API_KEY=your_opentripmap_api_key
```

Update the values according to your environment. The frontend and backend must use compatible API URLs and CORS settings.

Keep your `.env` file private and do not commit API keys, passwords, or other secrets to GitHub.

### 4. Start the backend

Open a terminal:

```bash
cd backend
npm install
npm run dev
```

The backend development script uses Nodemon to restart the server when source files change.

The default port in the backend configuration is `5000`.

### 5. Start the frontend

Open a separate terminal:

```bash
cd frontend
npm install
npm run dev
```

Vite will display the frontend's local development URL in the terminal.

Open that URL in your browser to access Destino.

## 🔌 API Overview

The backend exposes REST endpoints for authentication, trip management, activities, destination information, and administration.

| Endpoint prefix | Purpose |
|---|---|
| `/api/auth` | Registration, login, and password-related operations |
| `/api/trips` | Create, retrieve, delete, and inspect trips |
| `/api/activities` | Manage trip activities |
| `/api/user-activities` | Retrieve activities associated with a user |
| `/api/admin` | Administrator authentication and management |
| `/api/admin/dashboard` | Retrieve dashboard statistics |

Protected endpoints use JWT bearer tokens for authentication.

```http
Authorization: Bearer YOUR_JWT_TOKEN
```

Consult `backend/server.js` for the implemented endpoint methods, parameters, request bodies, and response formats.

## 🧮 Travel Information and Calculations

Destino uses geographical coordinates to calculate approximate distances with the Haversine formula. It also estimates travel duration using average speeds associated with transportation modes.

These duration estimates are approximate and should not be treated as live navigation or actual transport schedules.

Weather and nearby-place information depend on the availability and configuration of the integrated external services.

## 🔐 Security Considerations

Before deploying Destino publicly:

- Store all credentials and API keys in environment variables.
- Use a strong JWT secret and secure token handling.
- Require identity verification for password resets.
- Ensure users can access and modify only their own trips and activities.
- Enforce administrator-only access to administrative endpoints.
- Validate and sanitize incoming requests.
- Configure CORS with the correct frontend origins.
- Avoid exposing internal errors or sensitive information in API responses.

## 🔮 Future Enhancements

Potential improvements include:

- Interactive maps and route visualization.
- Day-wise itinerary generation.
- Budget breakdown and expense tracking.
- Flight and hotel search integrations.
- Trip sharing and collaborative planning.
- Exportable itineraries and travel reports.
- Notifications and travel reminders.
- Improved mobile responsiveness.

## 🎓 Project Purpose

Destino demonstrates the practical application of full-stack web development through frontend engineering, REST API development, relational database management, authentication, and third-party API integration.

The project explores how digital tools can simplify travel organization and help users manage trip information more efficiently.

## 👨‍💻 Author

**Abhay Vijayan**

GitHub: [@abhayvijayan](https://github.com/abhayvijayan)

## 📄 License

This repository currently includes a proprietary license notice in the `LICENCE` file. Refer to that file for the applicable usage and distribution restrictions.

---

*Destino — Plan your journey, organize your adventures.*
