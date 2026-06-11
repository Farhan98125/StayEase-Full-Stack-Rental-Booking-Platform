# StayEase: Full-Stack Rental Booking Platform

A simple full-stack rental booking platform built with **Node.js + Express + MongoDB (Mongoose) + EJS**. This project lets you manage rental properties (create, view, edit, and delete) and provides a UI to browse property listings.

> Note: The app currently uses a **property/listing** concept internally (CRUD). The UI and documentation below are branded for **StayEase**.

---

## Features

- **Browse properties**: View all available properties.
- **Add property**: Create a new property with title, description, image URL, price, location, and country.
- **View property details**: Open a page to see full information for a selected property.
- **Edit property**: Update property information.
- **Delete property**: Remove a property from the database.

---

## Tech Stack

- **Express** (server + routing)
- **EJS** (server-side templates)
- **MongoDB** + **Mongoose** (data modeling and persistence)
- **method-override** (support PUT/DELETE from HTML forms)

---

## Project Structure

- `app.js` - Express app, MongoDB connection, and routes
- `models/listing.js` - Mongoose schema/model for properties
- `views/listings/*.ejs` - UI pages (index/new/show/edit)
- `init/data.js` - Seed data (initial properties)
- `init/index.js` - Script to clear DB and insert seed data

---

## How it Works

### 1) Database Setup

- MongoDB is expected locally.
- Connection is handled in `app.js` and points to a MongoDB database.

### 2) Models

- Properties are stored using the Mongoose model in `models/listing.js`.
- Fields:
  - `title` (required)
  - `description`
  - `image` (stored as a URL string)
  - `price`
  - `location`
  - `country`

### 3) Routes (CRUD)

- **GET `/listings`**: Display all properties.
- **GET `/listings/new`**: Show form to add a new property.
- **POST `/listings`**: Create a new property.
- **GET `/listings/:id`**: Show property details.
- **GET `/listings/:id/edit`**: Show edit form.
- **PUT `/listings/:id`**: Update property data (via method-override).
- **DELETE `/listings/:id`**: Delete a property (via method-override).

---

## Setup & Run

### 1) Install Dependencies

```bash
npm install
```

### 2) Start the Server

```bash
node app.js
```

Then open in browser:

- `http://localhost:8080/listings`
- `http://localhost:8080/listings/new`

### 3) (Optional) Initialize Seed Data

If you want sample properties loaded into the database:

```bash
node init/index.js
```

---

## Important Notes

- The app uses **method-override** so HTML forms can perform `PUT` and `DELETE`.
- The `image` field is treated as a **URL string**.

---

## License

ISC

