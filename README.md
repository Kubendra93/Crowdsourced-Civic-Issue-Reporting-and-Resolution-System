# Crowdsourced Civic Issue Reporting and Resolution System

A web-based platform that allows citizens to report civic issues such as garbage dumps, potholes, and broken streetlights. Users can upload photos, add descriptions, and pin the issue location on a map. Government officials can view reports, track them, and update their status until they are resolved.

This project is developed for **SIH25031 – Smart India Hackathon** under the **Clean & Green Technology** theme.

---

## Problem Statement

Cities often face problems like garbage accumulation, damaged roads, and broken streetlights. These issues are sometimes not reported properly or take a long time to resolve.

This system provides a simple digital platform for citizens to easily report civic issues and helps authorities track and resolve them efficiently.

---

## Features

### Citizen Features
- User registration and login
- Report civic issues
- Upload photos of the issue
- Add description
- Pin the location on the map
- View reported issues
- Track issue status (Open, In Progress, Resolved)

### Official/Admin Features
- Secure login for officials
- Dashboard to view reports
- Update issue status
- Mark issues as resolved
- Filter reports by status

---

## Tech Stack

### Frontend
- HTML
- CSS
- JavaScript
- Leaflet.js or Google Maps API

### Backend
- Flask (Python) or Node.js (Express)

### Database
- SQLite or PostgreSQL

### File Storage
- Local storage or Cloudinary (free tier)

---

## System Workflow

1. User logs into the platform.
2. User reports an issue by uploading a photo and adding a description.
3. User pins the issue location on the map.
4. Data is sent to the backend via API.
5. Backend stores the report in the database.
6. Officials view reports from the dashboard.
7. Officials update the status of the issue until it is resolved.

---

## Project Structure

civic-issue-reporting-system/

frontend/
- index.html
- report.html
- dashboard.html
- css/
- js/

backend/
- app.py / server.js
- routes/
- models/

uploads/

database/
- civic_reports.db

README.md

---

## Installation and Setup

### Clone the Repository

git clone https://github.com/yourusername/civic-issue-reporting-system.git

cd civic-issue-reporting-system

---

### Backend Setup (Flask Example)

Install dependencies

pip install flask flask-cors flask-sqlalchemy

Run the server

python app.py

Server will start at

http://localhost:5000

---

### Frontend Setup

Open index.html in a browser

or run with Live Server in VS Code.

---

## API Endpoints

Create Report

POST /api/reports

Example request

{
"title": "Garbage Dump",
"description": "Garbage pile near the park",
"latitude": 12.9716,
"longitude": 77.5946
}

---

Get All Reports

GET /api/reports

---

Update Report Status

PUT /api/reports/:id

Example

status: "Resolved"

---

## Future Improvements

- Mobile application
- AI-based issue categorization
- Push notifications
- Heatmap visualization of civic problems
- Multi-language support
- Integration with government complaint portals

---

## Impact

- Encourages citizen participation
- Improves transparency
- Helps authorities resolve issues faster
- Supports cleaner and greener cities

---

## Contributors

Your Name  
Team Members

---

## License

This project is licensed under the MIT License.
