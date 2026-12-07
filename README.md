<div align="center">
  <h1>SMART-WASH</h1>
  <p><samp>laundry bookings · order tracking · fabric care</samp></p>
  <p>A laundry management system in development for customers and laundry shop staff.</p>
</div>

---

## Project Overview

Laundry shops often manage customer records, bookings, payments, and deliveries in separate places. SMART-WASH aims to bring these tasks into one web app. Customers will be able to browse services and prices, book laundry, and check order progress. Shop staff will be able to manage bookings, record payments, and coordinate deliveries.

## Current Progress

- **Frontend prototype** — Home introduces the service, Booking shows a sample booking form and fabric-care guidance, Orders displays example order statuses, and Rewards previews a customer rewards section.
- **Database** — The project report documents a MySQL database named `app_db` with sample records for users, shops, services, bookings, orders, order items, payments, employees, deliveries, and reviews. Foreign-key relationships still need testing.
- **Integration** — The prototype uses sample data. Connecting the pages to MySQL is planned through a Node.js and Express backend.

## Technology Stack

| Layer | Technology | Status |
| --- | --- | --- |
| Frontend | HTML, CSS, JavaScript | Prototype prepared |
| Backend | Node.js, Express | Planned |
| Database | MySQL, MySQL Workbench | Tables and sample records prepared |

## Repository

This repository currently contains the project README. The frontend prototype and database files have yet to be published here.

## Roadmap

- Build and test the Express API, connect it to MySQL, and validate the database relationships.
- Connect user, booking, order, and payment forms to the API.
- Build the shop staff interface and support updates to order and delivery status.
- Add customer reviews and develop the rewards feature.
- Explore how to generate fabric-care suggestions based on garment type.
