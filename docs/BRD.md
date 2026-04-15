# Business Requirements Document (BRD)

## 1. Project Overview
The project is a web-based e-commerce system for selling sports goods.  
It allows users to browse products, add them to a cart, place orders, and leave reviews.

---

## 2. Business Goals
- Provide an online platform for selling sports products
- Improve user experience for product browsing and purchasing
- Enable users to manage orders and shopping carts
- Support product feedback through reviews and ratings

---

## 3. Stakeholders
- Customers (users)
- Administrators (store managers)
- System owner / developer

---

## 4. User Roles

### Guest
- View products and categories
- Search products

### Registered User
- Add products to cart
- Place orders
- Leave reviews
- View order history

### Administrator
- Manage products and categories
- Manage orders
- Moderate reviews
- View statistics

---

## 5. Functional Requirements
- User registration and login
- Product catalog with categories
- Search and filtering of products
- Shopping cart functionality
- Order creation and processing
- Review and rating system
- Admin panel for managing system data
- Statistics and analytics module

---

## 6. Non-Functional Requirements
- Secure authentication (password hashing)
- Fast system response
- Reliable database operations (transactions)
- Scalable architecture (MVC pattern)
- Data consistency and integrity

---

## 7. Business Rules
- A user must be logged in to place an order
- A product must have available stock to be added to cart
- Orders are created with "Pending" status
- Reviews must be approved before becoming visible