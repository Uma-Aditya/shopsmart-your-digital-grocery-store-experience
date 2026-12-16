# ShopSmart — MERN E-Commerce Grocery & Retail Store

A full-stack e-commerce web application built with MongoDB, Express, React, and Node.js. It provides a customer storefront for browsing products, managing a shopping cart, and placing orders, alongside an admin dashboard for managing products, orders, and users.

## Overview

ShopSmart (also referenced as Shopez in internal comments) implements a standard RESTful e-commerce workflow: customers can register/log in with JWT authentication, browse products, persist cart items in `localStorage`, and submit orders, while administrators can create/update/delete products and update order statuses.

## Features

### Implemented
- **User Authentication:** Registration, login, and profile management using `bcryptjs` and `jsonwebtoken` (`/api/users`).
- **Product Catalog & Admin CRUD:** Browse product listings and details; administrators can create, update, and delete products (`/api/products`).
- **Shopping Cart & Order Placement:** Client-side cart persisted in `localStorage`, order submission (`POST /api/orders`), and customer order history (`/api/orders/my`).
- **Admin Management Views:** Separate admin routes for managing products (`/admin/products`), users (`/admin/users`), and orders (`/admin/orders`).
- **Database Seeder:** `backend/seed.js` script to populate sample data.

### Partial / Demo-Only
- **Simulated Checkout:** `frontend/src/pages/CheckoutPage.js` provides a payment method selector (`Credit Card`, `PayPal`, `Cash on Delivery`) without integrating an external payment gateway, and hardcodes `taxPrice` and `shippingPrice` to `0`.
- **Starter Components:** Unused template components (`ExampleCard.js`, `HelloWorld.js`) remain in `frontend/src/components/`.

## Technology Stack

- **Backend:** Node.js, Express `^4.18.2`, Mongoose `^8.16.0`, `bcryptjs ^3.0.2`, `jsonwebtoken ^9.0.2`, `cors ^2.8.5`, `dotenv ^16.5.0`, `nodemon ^3.1.10`
- **Frontend:** React `^19.1.0`, React DOM `^19.1.0`, React Router `^7.6.2`, Axios `^1.10.0`, `react-scripts ^5.0.1`
- **Database:** MongoDB

## Project Folder Structure

```text
shopsmart-your-digital-grocery-store-experience/
├── README.md
├── Documentation-and-Demo video/
│   └── shopsmart-your-digital-grocery-store-experience.docx
├── backend/
│   ├── config/db.js              # Mongoose connection setup
│   ├── controllers/              # orderController.js, productController.js, userController.js
│   ├── middleware/authMiddleware.js
│   ├── models/                   # Order.js, Product.js, User.js
│   ├── routes/                   # orderRoutes.js, productRoutes.js, userRoutes.js, testRoutes.js
│   ├── package.json
│   ├── seed.js
│   └── server.js                 # Express app entry point (proxy target port 5000)
└── frontend/
    ├── package.json              # Create React App config (proxy: http://localhost:5000)
    ├── public/
    └── src/
        ├── App.js
        ├── index.js
        ├── components/
        └── pages/
```

## Prerequisites

- Node.js and npm
- MongoDB instance (local or MongoDB Atlas)

## Installation and Setup

### 1. Backend

```bash
cd backend
npm install
```

Create `backend/.env`:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
PORT=5000
NODE_ENV=development
```

### 2. Frontend

```bash
cd frontend
npm install
```

*(Note: Because `frontend/package.json` pairs `react ^19.1.0` with `react-scripts ^5.0.1`, npm may require `--legacy-peer-deps` if peer dependency conflicts occur.)*

## How to Run

Start the backend server:

```bash
cd backend
npm run dev      # or: npm start
```

Start the frontend development server:

```bash
cd frontend
npm start
```

## Known Limitations

- **Connection String Logged to Console:** `backend/server.js` logs `process.env.MONGO_URI` at startup, which can expose database credentials in server logs.
- **Hardcoded JWT Fallback:** `backend/controllers/userController.js` and `backend/middleware/authMiddleware.js` fall back to `'devsecret'` if `JWT_SECRET` is not set.
- **Deprecated Mongoose Options:** `backend/config/db.js` passes `useNewUrlParser` and `useUnifiedTopology` (deprecated in Mongoose 8) and catches connection errors without exiting the process.
- **Backend Test Script Unconfigured:** `backend/package.json` `npm test` exits with `"Error: no test specified"`.
- **React 19 + CRA 5 Peer Conflict:** `react-scripts 5.0.1` officially targets React 18 while `frontend/package.json` specifies `react ^19.1.0`.

## License

No license file is currently present in this repository.
