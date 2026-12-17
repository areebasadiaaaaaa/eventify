# Eventify – Event Booking & Management System

Eventify is a modern and responsive event booking web application developed using React.js, JavaScript, HTML, CSS, and Bootstrap 5.

It allows users to explore upcoming events, view event details, book tickets, and manage their bookings. It also provides an Admin Dashboard to manage events.

## Live Demo

https://eventify-beta-taupe.vercel.app/

## GitHub Repository

https://github.com/areebasadiaaaaaa/eventify

## Technologies Used

- HTML5
- CSS3
- JavaScript (ES6)
- React.js
- Bootstrap 5
- React Hooks
- React Router DOM
- Local Storage
- Git & GitHub
- Vercel

## Main Features

### 1. Home Page
- Modern and responsive landing page.
- Attractive hero section.
- Featured and upcoming events.
- Event categories.
- Search functionality.

### 2. Events Page
- Display available events.
- Search events by name.
- Filter events by category.
- Sort events by price.
- View event details.

### 3. Event Details
- Event description and image.
- Date and time.
- Event location.
- Ticket price.
- Available seats.
- Book Now option.

### 4. Ticket Booking
- Booking form.
- Form validation.
- Automatic total price calculation.
- Booking confirmation.
- Save booking information in Local Storage.

### 5. My Bookings
- View booked events.
- Check booking information.
- Cancel bookings.

### 6. Admin Dashboard
- View total events and bookings.
- Add new events.
- Edit existing events.
- Delete events.
- Manage event information.

### 7. Contact Page
- Contact form.
- Form validation.
- Success message.

## Project Structure

```text
eventify/
│
├── public/
│
├── src/
│   ├── components/
│   │   ├── Navbar.jsx
│   │   ├── Footer.jsx
│   │   └── EventCard.jsx
│   │
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── Events.jsx
│   │   ├── EventDetails.jsx
│   │   ├── Booking.jsx
│   │   ├── MyBookings.jsx
│   │   ├── AdminDashboard.jsx
│   │   └── Contact.jsx
│   │
│   ├── App.jsx
│   ├── main.jsx
│   └── style.css
│
├── index.html
├── package.json
└── vite.config.js
```

## Installation and Setup

Follow these steps to run the project locally.

### 1. Clone Repository

```bash
git clone https://github.com/areebasadiaaaaaa/eventify.git
```

### 2. Open Project Folder

```bash
cd eventify
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Start Development Server

```bash
npm run dev
```

Open the local URL displayed in your terminal to view the application.

## Data Storage

Eventify uses browser Local Storage to save event and booking information. Data remains available after refreshing the browser on the same device and browser.

## Responsive Design

The application is designed to work on:

- Desktop
- Tablet
- Mobile Devices

## Deployment

The project is deployed using Vercel.

Live Website: https://eventify-beta-taupe.vercel.app/

## Learning Outcomes

Through this project, I practiced:

- Building reusable React components.
- Using React Hooks.
- Managing application state.
- Implementing CRUD operations.
- Working with Local Storage.
- Form validation.
- Search and filtering.
- Responsive web design.
- Git and GitHub.
- Deploying a React application using Vercel.

## Developer

**Areeba Sadia**

BS Computer Science

University of Gujrat

## License

This project is developed for educational and internship purposes.
