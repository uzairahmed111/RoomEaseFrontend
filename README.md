# RoomEase Web

## Mini Room Booking System - Frontend

RoomEase is a React-based frontend application connected with an ASP.NET Core 8 Web API backend.

This application provides a user interface for managing rooms, searching available rooms, creating bookings, viewing booking details, and cancelling reservations.

---

# Technology Stack

- React
- Vite
- JavaScript
- React Router DOM
- Axios
- Bootstrap
- React Toastify

---

# Installation

Clone the project and open the frontend folder:


roomease-web


Install required packages:


npm install


---

# Run Application

Start the development server:


npm run dev


Frontend will run on:


http://localhost:5173


---

# API Configuration

Axios API configuration is available in:


src/api/client.js


Backend API URL:


https://localhost:7192/api


---

# Project Structure


src

├── api
│
├── components
│
├── pages
│
├── routes
│
├── App.jsx
│
└── main.jsx


---

# Application Pages

## Dashboard

Displays:

- Total Rooms
- Active Bookings
- Today's Check-ins
- Today's Check-outs


## Rooms

Features:

- View all rooms
- Add new room
- Update room information
- Deactivate rooms


## Search & Book

Features:

- Select check-in date
- Select check-out date
- Search available rooms
- Create new booking


## Bookings

Features:

- View all bookings
- Filter bookings by status
- Filter bookings by room
- Cancel booking


## Booking Details

Displays:

- Booking ID
- Guest information
- Room information
- Check-in date
- Check-out date
- Booking status
- Total amount

---

# Frontend Features

✅ React Functional Components  
✅ React Hooks (useState, useEffect)  
✅ React Router Navigation  
✅ Axios API Integration  
✅ Bootstrap UI Components  
✅ Toast Notifications  
✅ Loading States  
✅ Error Handling  
✅ Form Validation  
✅ Responsive Layout  

---

# Booking Flow

1. User searches available rooms.
2. Available rooms are displayed.
3. User selects a room.
4. Guest information is entered.
5. Booking is created.
6. Booking appears in bookings list.
7. Booking can be cancelled when required.

---

# API Integration

Frontend communicates with backend APIs:

### Rooms


GET /api/rooms
POST /api/rooms
PUT /api/rooms/{id}
DELETE /api/rooms/{id}


### Bookings


GET /api/bookings
GET /api/bookings/{id}
POST /api/bookings
PUT /api/bookings/{id}/cancel


### Dashboard


GET /api/dashboard/summary


---

# Development Notes

- Only React functional components are used.
- API calls are handled using Axios.
- Routing is managed using React Router.
- UI styling is done using Bootstrap.
- Success and error messages are displayed using React Toastify.

---

# Author

Uzair Ahmed Qureshi 