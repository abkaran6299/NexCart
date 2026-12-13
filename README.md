# 🛒 NexCart - Full-Stack MERN E-Commerce Platform

![MongoDB](https://shields.io)
![Express.js](https://shields.io)
![React](https://shields.io)
![Node.js](https://shields.io)
![Tailwind CSS](https://shields.io)

**NexCart** is a modern, full-stack e-commerce web application built with the **MERN Stack** (MongoDB, Express.js, React.js, Node.js). It offers a smooth shopping experience for customers and a powerful dashboard for admins to manage products, users, and orders.

---

## ✨ Key Features

### 🛍️ Customer Features (Frontend)
* **User Authentication:** Secure Sign Up, Login, and JWT-based persistent sessions.
* **Product Browsing & Search:** Filter products by category, price, and keywords with a responsive UI.
* **Shopping Cart & Wishlist:** Add/remove items, update quantities, and view real-time price calculations.
* **Checkout & Order Tracking:** Seamless checkout flow with order history and status tracking.
* **User Profile:** Manage personal details and delivery addresses.

### 🛠️ Admin & Backend Features
* **Role-Based Access Control:** Separate protected routes for Customers and Admins (`authMiddleware` & `adminMiddleware`).
* **Product & Inventory Management:** Add, update, and delete products with cloud image uploads.
* **Cloud Media Storage:** Fast and optimized image handling powered by **Cloudinary**.
* **Automated Emails:** Order confirmations and account alerts via **Nodemailer**.
* **RESTful API Architecture:** Clean MVC pattern (`controllers`, `models`, `routes`, `middleware`, `config`).

---

## 🧰 Tech Stack

| Layer | Technologies Used |
| :--- | :--- |
| **Frontend** | React.js, React Router, Tailwind CSS, Axios, Context API / Redux |
| **Backend** | Node.js, Express.js |
| **Database** | MongoDB, Mongoose |
| **Authentication** | JSON Web Tokens (JWT), bcrypt.js |
| **Cloud & Tools** | Cloudinary (Images), Nodemailer (Emails), Git & GitHub |

---

## 📂 Folder Structure

```text
NexCart/
├── backend/
│   ├── config/          # MongoDB & Cloudinary configuration
│   ├── controllers/     # Business logic & request handlers
│   ├── middleware/      # JWT Auth & Admin role verification
│   ├── model/           # Mongoose schemas (User, Product, Order)
│   ├── routes/          # Express API routes
│   ├── utils/           # Helper utilities (Email sender)
│   ├── .env.example     # Backend environment variables template
│   ├── index.js         # Backend server entry point
│   └── package.json     # Backend dependencies
│
├── frontend/
│   ├── public/          # Static assets
│   ├── src/
│   │   ├── components/  # Reusable UI components (Navbar, Footer, ProductCard)
│   │   ├── pages/       # Application pages (Home, Login, Cart, Checkout, Admin)
│   │   ├── context/     # Global state management (AuthContext, CartContext)
│   │   ├── services/    # API calls using Axios
│   │   ├── App.jsx      # Main application routes
│   │   └── main.jsx     # React DOM entry point
│   ├── .env.example     # Frontend environment variables template
│   └── package.json     # Frontend dependencies
│
├── .gitignore           # Ignored files (node_modules, .env, dist)
└── README.md            # Project documentation
```

---

## 🚀 Installation & Local Setup

### 1. Clone the Repository
```bash
git clone https://github.com
cd NexCart
```

### 2. Backend Setup
```bash
cd backend
npm install
```
Create a `.env` file inside the `backend/` folder (see `.env.example`) and add:
```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
EMAIL_USER=your_email_address
EMAIL_PASS=your_email_app_password
```
Start the backend server:
```bash
npm run dev
```

### 3. Frontend Setup
Open a new terminal, navigate to the `frontend/` folder, and install dependencies:
```bash
cd frontend
npm install
```
Create a `.env` file inside the `frontend/` folder:
```env
VITE_API_URL=http://localhost:5000/api
```
Start the frontend development server:
```bash
npm run dev
```

---

## 🔗 Core API Endpoints

| Method | Endpoint | Description | Access |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Register a new user | Public |
| `POST` | `/api/auth/login` | Login user & get JWT token | Public |
| `GET` | `/api/auth/users` | Get all registered users | Admin |
| `GET` | `/api/products` | Fetch all products | Public |
| `POST` | `/api/products` | Create a new product | Admin |
| `POST` | `/api/orders` | Place a new order | Private |

---

## 👨‍💻 Author

**Karan**  
GitHub: [@abkaran6299](https://github.com)
