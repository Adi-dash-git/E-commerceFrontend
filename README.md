# 🛍️ Sales Savvy – E-Commerce Frontend
The **React.js frontend** for the Sales Savvy e-commerce platform — a modular, full-stack application built with **Java Spring Boot, React.js, and MySQL**. This module handles the entire customer and admin-facing user interface, communicating with the backend via secure REST APIs.

🔗 Backend Repository: [E-commerceBackend](https://github.com/Adi-dash-git/E-commerceBackend)

---

## 🚀 Features

* 🔐 JWT-based Login & Registration
* 👥 Role-Based UI (Admin & Customer views)
* 📦 Product Catalog Browsing & Search
* 🛒 Shopping Cart Management
* 📋 Order Placement & Order History
* 💳 Razorpay Payment Integration
* 📱 Fully Responsive Design
* ⚡ Fast Builds & HMR with Vite
* 🌐 Axios-based REST API Communication

---

## 🛠️ Tech Stack

* **React 18** – UI library
* **Vite** – Build tool & dev server
* **React Router DOM** – Client-side routing
* **Axios** – REST API communication
* **Lucide React** – Icon library
* **JavaScript (ES6+)**
* **HTML5 / CSS3**
* **ESLint** – Code linting

---

## 🏗️ Project Architecture

* The frontend is structured around the backend's modular services:

​```
SalesSavvyFrontend
│
├── Authentication UI
├── User Profile UI
├── Product Catalog UI
├── Cart UI
├── Order UI
└── Payment UI
​```
Each module maps to a corresponding backend service, keeping API calls organized and the UI easy to extend.

---

## ✨ Key Functionalities

### Authentication
* Login / Register forms
* JWT token storage & handling
* Protected/Private routes based on role

### User
* View & update profile
* Admin user management screens

### Product Catalog
* Browse products
* Search & filter by category
* Product detail view

### Cart
* Add to cart
* Update item quantity
* Remove items
* Cart summary view

### Orders
* Place order (checkout flow)
* View order history
* Track order status

### Payment
* Razorpay checkout integration
* Payment success/failure handling

---

## 📂 Project Structure
```
SalesSavvyFrontend/
│
├── public/ # Static assets
├── src/
│ ├── components/ # Reusable UI components
│ ├── pages/ # Route-level pages
│ ├── services/ # Axios API service calls
│ ├── context/ # Auth/global state (if used)
│ ├── assets/ # Images, icons, styles
│ ├── App.jsx
│ └── main.jsx
├── index.html
├── vite.config.js
├── eslint.config.js
└── package.json
```
---

## 🚀 Future Enhancements 🎯

- ❤️ Wishlist Page
- ⭐ Product Reviews & Ratings UI
- 🎟️ Coupon & Discount UI
- 📧 Order Email Notifications
- 📊 Admin Analytics Dashboard
- 🐳 Docker Support
- ⚙️ CI/CD Pipeline

---

## 👨‍💻 Author

**Aditya Dash**
* Full Stack Developer
* Java | Spring Boot | React.js | MySQL | REST APIs

---

## ⭐ Show Some Love

If you find this project useful, don't forget to ⭐ star the repository!
