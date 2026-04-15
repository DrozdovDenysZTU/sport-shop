# System Specification Document (SSD)

## 1. System Overview
The system is a web-based e-commerce application for selling sports goods.  
It is built using PHP MVC architecture and MySQL database.

The platform allows users to browse products, manage a shopping cart, place orders, and leave reviews.

---

## 2. Technology Stack
- Backend: PHP (MVC architecture)
- Database: MySQL
- Frontend: HTML, CSS, JavaScript
- Server: Apache (XAMPP)

---

## 3. Architecture (MVC)

### Models
- UserModel
- ProductModel
- CategoryModel
- CartModel
- OrderModel
- ReviewModel
- StatsModel
- Database (Singleton)

---

### Controllers

The system includes the following controllers:

- AdminController  
- AuthController  
- CartController  
- CategoryController  
- HomeController  
- OrderController  
- ProductController  
- ProfileController  
- ReviewController  
- StatsController  

---

### Controller Responsibilities

- **AdminController**
  - Manage products, categories, orders, reviews

- **AuthController**
  - User login, registration, authentication

- **CartController**
  - Add/remove products
  - Update cart items
  - Clear cart

- **CategoryController**
  - Display product categories

- **ProductController**
  - Display products
  - Filter/search products

- **OrderController**
  - Create orders
  - View order history

- **ProfileController**
  - Manage user profile

- **ReviewController**
  - Add and manage product reviews

- **StatsController**
  - Provide analytics (top products, ratings, users)

- **HomeController**
  - Display homepage and main content

---

### Views
- Product listing page
- Category page
- Cart page
- Order page
- User profile page
- Admin dashboard

---

## 4. Database Schema

### Users
- UserID (PK)
- Username
- Email
- PasswordHash
- Role
- FirstName
- LastName
- Address

---

### Categories
- CategoryID (PK)
- CategoryName
- Description

---

### Products
- ProductID (PK)
- ProductName
- Description
- Price
- Stock
- CategoryID (FK)
- ImageURL

---

### Cart
- CartID (PK)
- UserID (FK)
- ProductID (FK)
- Quantity

---

### Orders
- OrderID (PK)
- UserID (FK)
- OrderDate
- TotalAmount
- Status

---

### OrderDetails
- OrderDetailID (PK)
- OrderID (FK)
- ProductID (FK)
- Quantity
- Price

---

### Reviews
- ReviewID (PK)
- ProductID (FK)
- UserID (FK)
- Rating
- ReviewText
- ReviewDate
- Status

---

## 5. System Features
- User registration and authentication
- Product catalog with categories
- Shopping cart functionality
- Order creation and management
- Product reviews and ratings
- Admin panel for system management
- Statistics and analytics

---

## 6. Security
- Password hashing (bcrypt)
- Session-based authentication
- Role-based access (admin/user)
- Input validation

---

## 7. Performance Considerations
- Use of prepared statements (PDO)
- Optimized queries with JOINs
- Transaction handling for orders
- Stored procedures for statistics