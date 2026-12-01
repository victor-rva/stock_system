# Inventory Management System with Concurrency Control

This project implements a **RESTful API in Flask (Python)** backed by **MySQL**, accompanied by a **vanilla HTML, CSS, and JavaScript frontend**, simulating a **real-world inventory management dashboard**.

The focus is on demonstrating backend architecture best practices, **transactional concurrency control**, and framework-free integration between backend and frontend.

---

## Project Structure

```text
stock_system/
│
├─ backend/
│  ├─ app.py                      # Initializes Flask and registers blueprints
│  ├─ db.py                       # Manages MySQL connection via .env variables
│  ├─ schema.sql                  # Database table definitions
│  ├─ seed.sql                    # Initial seed data for testing
│  ├─ requirements.txt            # Python dependencies
│  ├─ .env                        # Environment variables (not committed)
│  │
│  ├─ routes/
│  │   ├─ products.py             # GET /products, GET /products/{id}
│  │   ├─ orders.py               # GET /orders, POST /orders
│  │   └─ admin_products.py       # Admin routes (/admin/products)
│  │
│  ├─ models/
│  │   ├─ product_model.py        # SQL queries related to products
│  │   └─ order_model.py          # SQL queries related to orders
│  │
│  ├─ services/
│  │   └─ order_service.py        # Transaction and concurrency logic
│  │
│  └─ tests/
│      └─ concurrency_test.py     # Concurrent requests stress test
│
├─ frontend/
│  ├─ index.html                  # Main inventory dashboard interface
│  ├─ css/
│  │   └─ style.css               # Dashboard styles
│  └─ js/
│      └─ script.js               # API integrations via fetch()
│
└─ README.md
```

---

## Setup and Running

### Requirements

- **Python 3.10+**
- **MySQL 8+**
- Modern web browser (e.g., Chrome)

---

### Create the Database and Tables

```bash
mysql -u root -p < backend/schema.sql
mysql -u root -p < backend/seed.sql
```

---

### Configure Environment Variables

Create a `.env` file inside the `backend/` directory based on the example below:

```env
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_db_password
DB_NAME=inventory_db
PORT=5000
```

---

### Install Dependencies

```bash
cd backend
pip install -r requirements.txt
```

---

### Run the Backend

```bash
python app.py
```

The API will start at:

http://localhost:5000

---

### Open the Frontend

Open `frontend/index.html` directly in your browser.

---

## Features

- **Product and order listing**
- **Order creation with concurrency control**
- **Full admin dashboard**:
  - Add product
  - Restock inventory
  - Remove product
  - Record sales
- **Error handling** and **stock validation**

---

## Database Schema

```sql
CREATE DATABASE IF NOT EXISTS inventory_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE inventory_db;

CREATE TABLE products (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  stock INT NOT NULL DEFAULT 0
);

CREATE TABLE orders (
  id INT AUTO_INCREMENT PRIMARY KEY,
  product_id INT NOT NULL,
  quantity INT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (product_id) REFERENCES products(id)
);

CREATE INDEX idx_orders_created_at ON orders (created_at DESC);
```

---

## API Endpoints

### Products

| Method  | Endpoint         | Description                    |
| :------ | :--------------- | :----------------------------- |
| **GET** | `/products`      | Lists all products             |
| **GET** | `/products/{id}` | Returns details of a product   |

---

### Orders

| Method   | Endpoint  | Body (JSON)                         | Description                                                      |
| :------- | :-------- | :---------------------------------- | :--------------------------------------------------------------- |
| **GET**  | `/orders` | —                                   | Lists all orders                                                 |
| **POST** | `/orders` | `{ "productId": 1, "quantity": 2 }` | Creates a new order, deducting stock with concurrency control    |

---

### Administration (Dashboard)

| Method     | Endpoint               | Body (JSON)                           | Description                 |
| :--------- | :--------------------- | :------------------------------------ | :-------------------------- |
| **POST**   | `/admin/products`      | `{ "name": "Pen", "stock": 10 }`      | Adds a new product          |
| **PATCH**  | `/admin/products/{id}` | `{ "action": "add", "amount": 5 }`    | Restocks product inventory  |
| **PATCH**  | `/admin/products/{id}` | `{ "action": "remove", "amount": 2 }` | Removes units from stock    |
| **DELETE** | `/admin/products/{id}` | —                                     | Removes product from system |

---

## Concurrency Test

The `backend/tests/concurrency_test.py` script simulates **multiple simultaneous requests** to the `POST /orders` endpoint.

This test ensures the system **never allows negative stock** and that **transactional locking** works as expected.

### Running the Test

```bash
cd backend/tests
python concurrency_test.py
```

Example expected output:

```text
[OK] Order 1 created
[OK] Order 2 created
[OK] Order 3 created
...
Final stock: 0
No concurrency errors detected
```

---

## Frontend

The interface was built **without frameworks**, using only:

- HTML5
- CSS3
- JavaScript (`fetch` API)

### Controls

- **"New Product" button** → calls `POST /admin/products`
- **"+ Stock" button** → calls `PATCH /admin/products/{id}`
- **"Sell" button** → opens modal and calls `POST /orders`
- **"Remove" button** → calls `DELETE /admin/products/{id}`
- **"Refresh" button** → reloads the product/order lists

---

## Tech Stack

| Layer        | Technology                                              |
| :----------- | :------------------------------------------------------ |
| **Backend**  | Python 3.10, Flask, Flask-CORS, MySQL Connector, Dotenv |
| **Database** | MySQL 8                                                 |
| **Frontend** | HTML, CSS, JavaScript                                   |
| **Testing**  | Python script with `requests` and `threading`           |
| **API Style**| REST (JSON)                                             |

---

## Concurrency Control

Concurrency control is implemented via **MySQL transactions and row-level locking (`FOR UPDATE`)**, ensuring data consistency even under simultaneous requests.

**Summary of the `process_order` flow:**

1. Begin transaction
2. Execute `SELECT stock FROM products WHERE id = %s FOR UPDATE`
3. Verify sufficient stock is available
4. Update stock (`UPDATE products SET stock = stock - %s`)
5. Insert record into `orders`
6. Execute `COMMIT`

If any step fails, a `ROLLBACK` is performed.

---

## requirements.txt

```txt
Flask==3.0.3
flask-cors==5.0.0
mysql-connector-python==9.0.0
python-dotenv==1.0.1
requests==2.31.0
```
