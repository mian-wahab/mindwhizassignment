 Mini E-Commerce Module

This is a mini e-commerce module built using Next.js (React) for frontend, Node.js + TypeScript + Express for backend, and MongoDB for database.  
It demonstrates frontend, backend, database, and API integration, with role-based access control (RBAC) for Admin and Customer users.

---

 🔹 Features

 Frontend (Next.js + React)
- Product Listing Page
  - Grid layout (3 products per row)
  - Product cards display image, name, price, and "View Details" button
  - Admin users see "Add Product" button
- Product Detail Page
  - Displays product name, image, description, price, and availability
- Add Product Page (Admin only)
  - Allows Admin to add new products to the database
- Login Page
  - Mock authentication with Admin and Customer roles
  - Redirects to Product Listing on login

 Backend (Node.js + TypeScript + Express)
- REST API Endpoints:
  - `GET /products` → List all products
  - `GET /products/:id` → Get product details
  - `POST /login` → Mock authentication (returns JWT + role)
  - `POST /products` → Add a product (Admin only)
- Role-Based Access Control (RBAC)
  - Admin → can add products
  - Customer → read-only access

 Database (MongoDB)
- Stores Products and User info
- Sample products
- Demonstrates basic CRUD operations

 Extra
- Environment variables used for DB URI and JWT secret
- Clean and minimal UI design
- Primary button color: `#39B54A`
- Error handling for invalid product IDs

---

 🛠 Tech Stack

- Frontend: Next.js (App Router), React, Axios, TypeScript
- Backend: Node.js, Express, TypeScript, Mongoose
- Database: MongoDB
- Authentication: JWT (mock)
- Styling: CSS

---

 🔧 Project Structure

frontend/
├── app/
│ ├── page.tsx # Product Listing (Home)
│ ├── login/page.tsx # Login Page
│ ├── add-product/page.tsx # Add Product (Admin)
│ └── product/[id]/page.tsx # Product Detail Page
├── components/
│ └── ProductCard.tsx
└── globals.css

backend/
├── src/
│ ├── controllers/
│ │ ├── productController.ts
│ │ └── authController.ts
│ ├── routes/
│ │ ├── productRoutes.ts
│ │ └── authRoutes.ts
│ ├── models/
│ │ ├── Product.ts
│ │ └── User.ts
│ ├── middleware/
│ │ └── authMiddleware.ts
│ ├── seed.ts
│ └── server.ts
└── package.json



