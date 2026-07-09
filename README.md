# 🛒 E-Commerce Website

![React](https://img.shields.io/badge/React-Frontend-61DAFB?logo=react)
![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?logo=node.js)
![Express](https://img.shields.io/badge/Express.js-API-000000?logo=express)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?logo=mongodb)
![JWT](https://img.shields.io/badge/JWT-Authentication-orange)
![Bootstrap](https://img.shields.io/badge/Bootstrap-Responsive-7952B3?logo=bootstrap)

---

## 📖 Overview

This project is a **Full Stack E-Commerce Web Application** developed as part of a **Web Development Major Project**.

The application provides a complete online shopping experience where users can browse products, manage shopping carts, place orders, and track purchases, while administrators can manage products, customers, and orders through a dedicated dashboard.

The project follows a modern client-server architecture with secure authentication, RESTful APIs, and database-driven product management.

---

# ✨ Features

## 👤 User Module

- User Registration
- Secure Login & Authentication
- Browse Products
- Product Details Page
- Shopping Cart
- Place Orders
- Cash on Delivery Checkout
- View Order History
- Order Confirmation
- Logout

---

## 🔐 Admin Module

- Admin Login
- Dashboard
- Add Products
- Update Products
- Delete Products
- View Orders
- View Customers
- Manage Inventory
- Logout

---

# 🚀 Additional Features

- Responsive Design
- JWT Authentication
- Protected Routes
- REST APIs
- Product Search
- Category Filtering
- Form Validation
- Session Management
- Error Handling

---

# 🛠 Tech Stack

## Frontend

- React.js
- HTML5
- CSS3
- Bootstrap / Tailwind CSS
- JavaScript (ES6)

## Backend

- Node.js
- Express.js

## Database

- MongoDB
- Mongoose

## Authentication

- JSON Web Token (JWT)
- bcrypt.js

## Version Control

- Git
- GitHub

---

# 📂 Project Structure

```
E-Commerce-Website/
│
├── client/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── context/
│   │   ├── assets/
│   │   └── App.js
│
├── server/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── uploads/
│   └── server.js
│
├── screenshots/
│
├── README.md
│
└── package.json
```

---

# 🖥 Pages

## User Pages

- Home
- Register
- Login
- Products
- Product Details
- Shopping Cart
- Checkout
- Orders
- User Profile

---

## Admin Pages

- Admin Login
- Dashboard
- Product Management
- Customer Management
- Order Management

---

# 📦 Database Models

### User

- Name
- Email
- Password
- Address
- Phone

---

### Product

- Product Name
- Description
- Category
- Price
- Stock
- Images

---

### Cart

- User ID
- Product ID
- Quantity

---

### Order

- User
- Ordered Products
- Total Price
- Delivery Address
- Payment Method
- Order Status

---

# 🔐 Authentication

The application uses

- JWT Authentication
- Password Hashing (bcrypt)
- Protected User Routes
- Protected Admin Routes

---

# 📡 REST API

### Authentication

```
POST /api/auth/register
POST /api/auth/login
```

### Products

```
GET    /api/products
GET    /api/products/:id
POST   /api/products
PUT    /api/products/:id
DELETE /api/products/:id
```

### Cart

```
GET    /api/cart
POST   /api/cart
DELETE /api/cart/:id
```

### Orders

```
POST   /api/orders
GET    /api/orders
GET    /api/orders/:id
```

---

# 📷 Screenshots

Add screenshots inside the **screenshots/** folder.

Example:

```
screenshots/

home.png

products.png

cart.png

checkout.png

admin-dashboard.png
```

Then use

```markdown
## Home

![Home](screenshots/home.png)

## Products

![Products](screenshots/products.png)

## Cart

![Cart](screenshots/cart.png)

## Admin Dashboard

![Dashboard](screenshots/admin-dashboard.png)
```

---

# ⚙ Installation

Clone the repository

```bash
git clone https://github.com/yourusername/ecommerce-website.git
```

Navigate to project

```bash
cd ecommerce-website
```

Install frontend dependencies

```bash
cd client
npm install
```

Install backend dependencies

```bash
cd ../server
npm install
```

Create a `.env` file

```
PORT=5000

MONGODB_URI=your_mongodb_connection

JWT_SECRET=your_secret_key
```

Run backend

```bash
npm run dev
```

Run frontend

```bash
npm start
```

---

# 🎯 Future Enhancements

- Razorpay / Stripe Integration
- Wishlist
- Product Reviews
- Ratings
- Coupons
- Email Notifications
- Google Login
- Dark Mode
- AI Product Recommendations
- Order Tracking
- Live Chat Support

---

# 📚 Learning Outcomes

This project strengthened my understanding of:

- Full Stack Web Development
- REST API Development
- Authentication & Authorization
- MongoDB Database Design
- React State Management
- CRUD Operations
- MVC Architecture
- Secure Password Storage
- Responsive UI Design
- Git & GitHub Workflow

---

# 👨‍💻 Author

**Gurjyot Singh**

MCA (Cloud Computing & DevOps)

GitHub:
https://github.com/GurjyotSingh740-gk

LinkedIn:
https://linkedin.com/in/gurjyot-singh

---

## ⭐ If you found this project helpful, please consider giving it a star!
