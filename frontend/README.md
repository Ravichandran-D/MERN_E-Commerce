# MERN E-Commerce - User Frontend

This is the public-facing storefront for the Forever E-Commerce application. Built with React and Vite, it offers a responsive and interactive shopping experience where users can browse collections, manage their cart, and place orders securely.

## ✨ Features

- **Home Page**: Showcases latest collections, best-sellers, and promotional banners.
- **Product Browsing**: Filter products by category (Men, Women, Kids) and type (Topwear, Bottomwear). Sort by price or relevance.
- **Product Details**: High-quality image gallery, size selection, description, and related product recommendations.
- **Smart Search**: Real-time search functionality to find products instantly.
- **Shopping Cart**: Persistent cart state managed via Context API.
- **Secure Checkout**: Integrated with **Stripe** and **Razorpay** for payments, plus Cash on Delivery (COD).
- **User Accounts**: Registration and Login to track orders and save details.
- **Order History**: "My Orders" section to track delivery status.
- **Responsive Design**: Optimized for mobile, tablet, and desktop screens.

## 🛠️ Tech Stack

- **Framework**: React (v19)
- **Build Tool**: Vite
- **Routing**: React Router DOM
- **Styling**: Tailwind CSS
- **State Management**: React Context API
- **HTTP Client**: Axios
- **Notifications**: React Toastify

## 📂 Project Structure

The frontend is organized to separate pages, reusable components, and global state logic.

```
frontend/
├── public/
│   └── # Static assets
├── src/
│   ├── assets/
│   │   └── # Images, icons, and static data assets
│   ├── components/
│   │   ├── Footer.jsx       # Site footer
│   │   ├── Navbar.jsx       # Responsive navigation bar
│   │   ├── ProductItem.jsx  # Reusable product card
│   │   ├── SearchBar.jsx    # Search input component
│   │   └── # Other UI components (Hero, Title, etc.)
│   ├── context/
│   │   └── ShopContext.jsx  # Global state (products, cart, auth token)
│   ├── pages/
│   │   ├── About.jsx        # About Us page
│   │   ├── Cart.jsx         # Shopping cart page
│   │   ├── Collection.jsx   # All products with filters
│   │   ├── Contact.jsx      # Contact page
│   │   ├── Home.jsx         # Landing page
│   │   ├── Login.jsx        # Login/Register page
│   │   ├── Orders.jsx       # User order history
│   │   ├── PlaceOrder.jsx   # Checkout page
│   │   └── Product.jsx      # Single product details
│   ├── App.jsx              # Main app component with routes
│   ├── index.css            # Tailwind directives and global styles
│   └── main.jsx             # Entry point
├── .env.example             # Environment variable template
├── .gitignore
├── index.html
├── package.json
└── vite.config.js
```

## 🚀 Getting Started

Follow these steps to run the frontend application locally.

### Prerequisites

- Node.js (v18.x or higher)
- npm
- The **Backend Server** must be running (usually on port 4000).

### Installation

1.  **Navigate to the frontend directory**:
    ```sh
    cd frontend
    ```

2.  **Install dependencies**:
    ```sh
    npm install
    ```

3.  **Set up environment variables**:
    Create a `.env` file in the `frontend` root directory.
    ```sh
    cp .env.example .env
    ```
    Open `.env` and configure your backend URL and payment keys.

4.  **Run the development server**:
    ```sh
    npm run dev
    ```
    The app will be available at `http://localhost:5173`.

## 📜 Available Scripts

- `npm run dev`: Starts the development server.
- `npm run build`: Builds the app for production.
- `npm run lint`: Runs ESLint to check for code quality.
- `npm run preview`: Locally previews the production build.