# Shipment Management

A small shipment management application with a Spring Boot REST API, MongoDB storage, and a React + TypeScript web interface built with Vite.

## Features

- Create, view, edit, and delete shipment records.
- Store a sender, receiver, destination, and status for each shipment.
- Access the same data through the REST API or the web interface.

## Requirements

- Java 21
- Node.js and npm
- A running MongoDB instance or hosted MongoDB deployment

## Start the application

### 1. Configure MongoDB

The API reads its connection string from the `MONGODB_URI` environment variable. In PowerShell, set it in the terminal you will use to run the API:

```powershell
$env:MONGODB_URI = "mongodb://localhost:27017/shipmentdb"
```

For a hosted database, use its connection URI and keep credentials out of source control.

### 2. Run the API

From the repository root:

```powershell
.\mvnw.cmd spring-boot:run
```

The API listens on `http://localhost:8081`.

### 3. Run the web interface

In a second terminal:

```powershell
cd shipment-ui
npm install
npm run dev
```

Open the local URL printed by Vite (usually `http://localhost:5173`). The API currently allows browser requests from `http://localhost:3000` only, so configure Vite to use port 3000 or change the `@CrossOrigin` origin in `ShipmentController` to match the UI URL.

## REST API

Base URL: `http://localhost:8081/api/shipments`

| Method | Endpoint | Description | Response |
| --- | --- | --- | --- |
| `GET` | `/api/shipments` | List all shipments | `200 OK` |
| `GET` | `/api/shipments/{id}` | Get one shipment | `200 OK` or `404 Not Found` |
| `POST` | `/api/shipments` | Create a shipment | `201 Created` |
| `PUT` | `/api/shipments/{id}` | Update a shipment | `200 OK` or `404 Not Found` |
| `DELETE` | `/api/shipments/{id}` | Delete a shipment | `204 No Content` or `404 Not Found` |

Shipment request fields:

```json
{
  "senderName": "Alex Morgan",
  "receiverName": "Sam Lee",
  "destination": "Colombo",
  "status": "PENDING"
}
```

The API does not currently validate status values. The interface offers `PENDING`, `IN_TRANSIT`, and `DELIVERED`. MongoDB assigns each shipment an `id`; include the fields above in a `PUT` request, while the ID goes in the URL.

Example create request:

```bash
curl -X POST http://localhost:8081/api/shipments \
  -H "Content-Type: application/json" \
  -d '{"senderName":"Alex Morgan","receiverName":"Sam Lee","destination":"Colombo","status":"PENDING"}'
```

## Build

Build the API:

```powershell
.\mvnw.cmd clean package
```

Build the web interface:

```powershell
cd shipment-ui
npm run build
```
