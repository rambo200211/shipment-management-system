# Shipment Management System

## Ceylon Swift Shipping

A full-stack web application for managing shipments using React,
TypeScript, Spring Boot, and MongoDB Atlas.

## Academic Information

- University: University of Kelaniya
- Department: Statistics & Computer Science
- Module: COSC 32133 / BECS 32263
- Module Name: Full-Stack Software Development
- Lab Sheet: 12
- Academic Year: 2024/2025 (Semester II)

## Features

- View all shipments
- Add new shipments
- Update existing shipments
- Delete shipments with confirmation
- Form validation
- Shipment status badges
- Client-side routing
- API error handling
- Persistent data storage using MongoDB Atlas

## Technologies Used

### Frontend

- React
- TypeScript
- Vite
- Bootstrap
- Axios
- React Router DOM

### Backend

- Java
- Spring Boot
- Spring Web
- Spring Data MongoDB
- Lombok
- Maven

### Database

- MongoDB Atlas

## Prerequisites

- Java 17 or later
- Node.js and npm
- Git
- MongoDB Atlas account

## How to Run the Application

### 1. Clone the Repository

```bash
git clone https://github.com/rambo200211/shipment-management-system.git
cd shipment-management-system
```

### 2. Configure MongoDB

Create a MongoDB Atlas database and obtain your connection URI.

Set the environment variable using PowerShell:

```powershell
$env:MONGODB_URI = "YOUR_MONGODB_CONNECTION_URI"
```

The backend reads the environment variable through
application.properties:

```properties
server.port=8081
spring.data.mongodb.uri=${MONGODB_URI}
```

Actual database credentials are not included in this repository
for security reasons.

### 3. Run the Backend

Run the following command from the project root directory:

```powershell
.\mvnw.cmd spring-boot:run
```

Backend URL:

http://localhost:8081

### 4. Run the Frontend

Open a new terminal:

```bash
cd shipment-ui
npm install
npm run dev
```

Frontend URL:

http://localhost:3000

## REST API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/shipments | Get all shipments |
| GET | /api/shipments/{id} | Get a shipment by ID |
| POST | /api/shipments | Create a shipment |
| PUT | /api/shipments/{id} | Update a shipment |
| DELETE | /api/shipments/{id} | Delete a shipment |

## Frontend Routes

| Route | Description |
|-------|-------------|
| / | Shipment list |
| /add-shipment | Add shipment form |
| /update-shipment/:id | Update shipment form |
| * | Page not found |

## Shipment Statuses

- PENDING
- IN_TRANSIT
- DELIVERED

## Application Architecture

React Frontend
       |
       | Axios HTTP Requests
       v
Spring Boot REST API
       |
       v
MongoDB Atlas

## Security

- Database credentials are managed using environment variables.
- Sensitive configuration files are excluded using .gitignore.
- CORS is configured to allow the React frontend.

## Author

- Name: U.K.R.Bhagya
- Student Number: PS/2022/229
- University of Kelaniya

## Purpose

This project was developed for academic purposes as part of
Lab Sheet 12 of the Full-Stack Software Development module.
