# 🛒 E-Commerce REST API

A backend REST API built with **Node.js**, **Express**, **MongoDB**, and **JWT Authentication**.

---

## 🛠 Tech Stack
- Node.js + Express
- MongoDB + Mongoose
- JWT (JSON Web Tokens)
- bcryptjs (password hashing)

---

## 📁 Project Structure
```
ecommerce-api/
├── config/
│   └── db.js              ← MongoDB connection
├── controllers/
│   ├── authController.js  ← register, login, getMe
│   └── productController.js ← CRUD operations
├── middleware/
│   └── authMiddleware.js  ← JWT protect + adminOnly
├── models/
│   ├── User.js            ← User schema
│   └── Product.js         ← Product schema
├── routes/
│   ├── auth.js
│   └── products.js
├── .env.example
├── server.js
└── package.json
```

---

## ⚡ Quick Start

```bash
# 1. Clone the repo
git clone https://github.com/your-username/ecommerce-api.git
cd ecommerce-api

# 2. Install dependencies
npm install

# 3. Set up environment
cp .env.example .env
# Edit .env with your MongoDB URI and JWT secret

# 4. Run the server
npm run dev
```

---

## 🔌 API Endpoints

### Auth
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| POST | `/api/auth/register` | Public | Register new user |
| POST | `/api/auth/login` | Public | Login and get token |
| GET | `/api/auth/me` | Protected | Get current user |

### Products
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| GET | `/api/products` | Public | Get all products |
| GET | `/api/products/:id` | Public | Get single product |
| POST | `/api/products` | Admin only | Create product |
| PUT | `/api/products/:id` | Admin only | Update product |
| DELETE | `/api/products/:id` | Admin only | Delete product |

---

## 🔐 How Authentication Works

1. Register → get a JWT token
2. Add token to request header:
```
Authorization: Bearer YOUR_TOKEN_HERE
```
3. Access protected routes

---

## 🔍 Query Filters for Products

```
GET /api/products?category=Electronics
GET /api/products?minPrice=100&maxPrice=500
GET /api/products?search=phone
```

---

## 📄 License
MIT
