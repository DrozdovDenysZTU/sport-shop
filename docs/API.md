# API Documentation (Sports Store)

Base URL:
http://localhost/SportShop

---

## 1. Get Products by Category

### GET /products/category/{id}

Description:
Returns all products that belong to a specific category.

---

### Response 200:
```bash
[
  {
    "ProductID": 1,
    "ProductName": "Football ball",
    "Price": 500,
    "Stock": 10,
    "CategoryID": 2
  },
  {
    "ProductID": 2,
    "ProductName": "Basketball ball",
    "Price": 450,
    "Stock": 8,
    "CategoryID": 2
  }
]
```

---

## 2. Add Product to Cart

### POST /cart/add

Description:
Adds a product to the user's cart.  
If product already exists in cart — quantity is increased.

---

### Request body:
```bash
{
  "product_id": 1,
  "quantity": 2
}
```

---

### Response 200:
```bash
{
  "success": true,
  "message": "Product added to cart"
}
```

---

## ❌ Error Response
```bash
{
  "success": false,
  "message": "Unable to add product"
}
```