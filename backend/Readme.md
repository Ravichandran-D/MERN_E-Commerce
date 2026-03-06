# MERN E-Commerce - Backend API

This is the backend server for the Forever Full-Stack E-commerce Application. It's a robust Node.js and Express.js application that provides a complete set of RESTful APIs to power both the user-facing frontend and the admin dashboard.

## ✨ Features

- **Secure Authentication**: JWT-based authentication for both regular users and a dedicated admin. Passwords are securely hashed using `bcrypt`.
- **Product Management**: Full CRUD (Create, Read, Update, Delete) functionality for products.
- **Image Handling**: Product image uploads are handled using `multer` and stored on `Cloudinary` for efficient, cloud-based media management.
- **Cart Management**: Persistent shopping cart functionality for logged-in users.
- **Order Processing**: A complete workflow for placing and managing orders.
- **Payment Gateway Integration**: Seamlessly integrated with **Stripe** and **Razorpay** for secure online payments, plus a **Cash on Delivery (COD)** option.
- **Admin Capabilities**: Specialized endpoints for admins to manage all products and update order statuses.

## 🛠️ Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB with Mongoose for Object Data Modeling (ODM).
- **Authentication**: JSON Web Token (JWT) for stateless auth and Bcrypt for password hashing.
- **File Uploads**: Multer for handling `multipart/form-data` and Cloudinary for cloud storage.
- **Payment Processing**: Stripe and Razorpay.
- **Middleware**: CORS for enabling cross-origin requests.
- **Utilities**: dotenv for environment variables, Nodemon for development auto-reloading, and validator for data validation.

## 📂 Project Structure

The backend follows a modular, feature-oriented structure to keep the codebase organized and maintainable.

```
backend/
├── config/                # Database (MongoDB) and Cloudinary configurations
├── controllers/           # Business logic for API endpoints (e.g., User, Product, Cart, Order)
├── middleware/            # Authentication and file upload middleware (e.g., Auth, AdminAuth, Multer)
├── models/                # Mongoose schemas for MongoDB collections (e.g., User, Product, Order)
├── routes/                # Express route definitions
├── .env.example           # Template for environment variables
├── .gitignore
├── package.json
└── server.js              # Main Express server entry point
```

## 🚀 Getting Started

Follow these instructions to get the backend server up and running on your local machine.

### Prerequisites

- Node.js (v18.x or higher)
- npm
- A MongoDB Atlas account (or a local MongoDB instance)
- A Cloudinary account
- Stripe and Razorpay accounts for payment testing

### Installation

1.  **Navigate to the backend directory**:
    ```sh
    cd backend
    ```

2.  **Install dependencies**:
    ```sh
    npm install
    ```

3.  **Set up environment variables**:
    Create a `.env` file by copying the example template.
    ```sh
    cp .env.example .env
    ```
    Now, open the `.env` file and fill in your credentials for the database, JWT secret, payment gateways, and Cloudinary.

4.  **Run the development server**:
    ```sh
    npm run server
    ```
    The server will start on `http://localhost:4000` (or the port specified in your `.env` file) and will automatically restart on file changes.

## 📜 Available Scripts

- `npm run server`: Starts the development server with `nodemon`.
- `npm start`: Starts the server in production mode with `node`.

## 🔑 Environment Variables

Create a `.env` file in the `backend` root with the following variables. Refer to `.env.example`.

```env
PORT=4000
MONGODB_URI=
JWT_SECRET=
ADMIN_EMAIL=
ADMIN_PASSWORD=
CLOUDINARY_API_KEY=
CLOUDINARY_SECRET_KEY=
CLOUDINARY_NAME=
STRIPE_SECRET_KEY=
RAZORPAY_KEY_SECRET=
RAZORPAY_KEY_ID=
```

## 🔗 API Endpoints

All endpoints are prefixed with `/api`.

### User Routes (`/user`)

- `POST /register`: Register a new user.
- `POST /login`: Log in a user and receive a JWT.
- `POST /admin`: Log in an admin and receive a JWT.

### Product Routes (`/product`)

- `POST /add`: Add a new product (Admin only).
- `GET /list`: Get a list of all products.
- `POST /remove`: Remove a product by ID (Admin only).
- `POST /single`: Get details for a single product by ID.

### Cart Routes (`/cart`)

- `POST /add`: Add an item to the user's cart (User auth required).
- `POST /update`: Update item quantity in the cart (User auth required).
- `POST /get`: Retrieve the user's current cart (User auth required).

### Order Routes (`/order`)

- `POST /list`: Get a list of all orders (Admin only).
- `POST /status`: Update an order's status (Admin only).
- `POST /place`: Place a new order with Cash on Delivery (User auth required).
- `POST /stripe`: Create a Stripe payment session (User auth required).
- `POST /razorpay`: Create a Razorpay payment order (User auth required).
- `POST /userorders`: Get all orders for the logged-in user (User auth required).
- `POST /verifystripe`: Verify a Stripe payment after redirection (User auth required).
- `POST /verifyrazorpay`: Verify a Razorpay payment after transaction (User auth required).