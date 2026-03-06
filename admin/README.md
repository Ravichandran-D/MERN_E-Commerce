# MERN E-Commerce - Admin Dashboard
 
This is the admin dashboard for the MERN E-Commerce platform, built with React and Vite. It provides administrators with the tools to manage products, users, orders, and view sales analytics.
 
## ✨ Features
 
- **Dashboard Analytics:** View key metrics like total sales, user registrations, and order volume.
+- **Product Management:** Create, Read, Update, and Delete (CRUD) products in the catalog.
+- **Order Management:** View and update the status of customer orders.
+- **User Management:** View and manage registered users.
+- **Secure Authentication:** JWT-based authentication for protected admin routes.
 
+## 🛠️ Tech Stack
 
- **Frontend:**
  - [React](https://reactjs.org/)
  - [Vite](https://vitejs.dev/)
  - [React Router](https://reactrouter.com/) for routing
  - [Tailwind CSS](https://tailwindcss.com/) for styling
  - [Axios](https://axios-http.com/) for API requests
  - [React Toastify](https://github.com/fkhadra/react-toastify) for notifications
+- **Development:**
+  - [ESLint](https://eslint.org/) for code linting

## 📂 Project Structure

The project follows a component-based structure to keep the codebase organized and scalable.

```
admin/
├── public/
│   └── # Static assets
├── src/
│   ├── api/
│   │   └── # API call functions (e.g., using Axios)
│   ├── assets/
│   │   └── # Images, fonts, and other static assets
│   ├── components/
│   │   ├── common/ # Reusable UI components (Button, Modal, Input)
│   │   └── layout/ # Main layout components (Sidebar, Navbar)
│   ├── context/
│   │   └── # React context providers (e.g., AuthContext.jsx)
│   ├── hooks/
│   │   └── # Custom React hooks
│   ├── pages/
│   │   ├── Dashboard.jsx
│   │   ├── LoginPage.jsx
│   │   ├── ProductsPage.jsx
│   │   └── # Other page components for the admin panel
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── .env.example # Environment variable template
├── .eslintrc.cjs
├── .gitignore
├── index.html
├── package.json
└── vite.config.js
```

## 🚀 Getting Started

Follow these instructions to get the project up and running on your local machine.

### Prerequisites

- Node.js (v18.x or higher)
- npm

### Installation

1.  **Clone the repository:**
    ```sh
    git clone https://github.com/your-username/your-repo-name.git
    cd admin
    ```

2.  **Install dependencies:**
    ```sh
    npm install
    ```

3.  **Set up environment variables:**
    Create a `.env` file in the root of the `admin` directory and add the backend API URL.
    ```
    VITE_API_BASE_URL=http://localhost:5000/api
    ```

4.  **Run the development server:**
    ```sh
    npm run dev
    ```
    The application will be available at `http://localhost:5174`.

## 📜 Available Scripts

- `npm run dev`: Starts the development server with Hot Module Replacement (HMR).
- `npm run build`: Bundles the app for production.
- `npm run lint`: Lints the codebase using ESLint.
- `npm run preview`: Serves the production build locally for preview.
