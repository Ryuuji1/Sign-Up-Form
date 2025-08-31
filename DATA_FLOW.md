# Data Collection Flow

This document explains how data is collected and stored in the Baztekhan Tournament Registration system.

## Data Flow Diagram

```
┌─────────────────┐    1. User fills form    ┌──────────────────┐
│                 │ ────────────────────────→ │                  │
│   User's Browser│                          │  Frontend (HTML) │
│                 │ ←──────────────────────── │                  │
└─────────────────┘    2. Display form       └──────────────────┘
                               
        │                                                │
        │ 3. Submit form data                        4. Send data to
        │                                                │   backend API
        ↓                                                ↓
┌─────────────────┐                          ┌──────────────────┐
│                 │                          │                  │
│  Backend Server │ ←──────────────────────── │  Express Server  │
│  (Node.js)      │    5. Process data       │  (server.js)     │
│                 │                          │                  │
└─────────────────┘                          └──────────────────┘
        │                                                │
        │ 6. Store data                                  │
        ↓                                                │
┌─────────────────┐                          ┌──────────────────┐
│                 │                          │                  │
│  Database       │ ←──────────────────────── │  SQLite          │
│  (registrations.db)                        │                  │
│                 │    7. Save record        └──────────────────┘
└─────────────────┘
                               
        │
        │ 8. Confirm success
        ↓
┌─────────────────┐
│                 │
│   User's Browser│
│   (Thank you page)
│                 │
└─────────────────┘
```

## Detailed Explanation

### 1. User Interaction
- User visits the registration page (`index.html`)
- User fills out the form with their information
- User clicks the "Submit Registration" button

### 2. Frontend Processing
- JavaScript captures the form data
- JavaScript sends the data to the backend API endpoint (`/api/register`) using fetch

### 3. Backend Processing
- Express server receives the POST request at `/api/register`
- Server validates the data
- Server prepares an SQL statement to insert the data

### 4. Database Storage
- SQLite database (`registrations.db`) stores the registration data
- A new record is created in the `registrations` table with:
  - Student name
  - Age
  - School
  - Instructor
  - Guardian
  - Registration date/time

### 5. Response
- Backend sends a success response back to the frontend
- Frontend displays the thank you page with confirmation details

## Admin Access
Administrators can view all registrations by visiting `/admin` which:
- Fetches all registration data from the database via the `/api/registrations` endpoint
- Displays the data in a table format
- Allows refreshing the data

## Data Storage Location
When published and running:
- The SQLite database file (`registrations.db`) is created in the same directory as the server script
- All registration data is stored in this file
- The file persists between server restarts