# E-Commerce Database Management System

## Overview
This project implements a relational database management system for an **E-Commerce Store** using MySQL. The database is designed to manage customers, products, categories, orders, order items, payments, and addresses, with well-defined relationships and constraints to ensure data integrity and scalability.

## Use Case
The database supports a typical e-commerce platform, enabling functionalities such as:
- Customer account management
- Product catalog and category organization
- Order processing and tracking
- Payment handling
- Address management for shipping

## Database Schema
The database (`e_commerce`) consists of the following tables with their respective relationships and constraints:

### Tables
1. **Customers**
   - Stores customer information (e.g., name, email, password).
   - Constraints: `customer_id` (Primary Key), `email` (Unique), `NOT NULL` on required fields.
   
2. **Addresses**
   - Stores customer shipping addresses.
   - Relationships: One-to-Many with `Customers` (a customer can have multiple addresses).
   - Constraints: `address_id` (Primary Key), `customer_id` (Foreign Key), `NOT NULL` on required fields.

3. **Categories**
   - Stores product categories (e.g., Electronics, Clothing).
   - Constraints: `category_id` (Primary Key), `name` (Unique).

4. **Products**
   - Stores product details (e.g., name, price, stock quantity).
   - Constraints: `product_id` (Primary Key), `NOT NULL` on required fields.

5. **Product_Categories**
   - Junction table for Many-to-Many relationship between `Products` and `Categories`.
   - Constraints: Composite Primary Key (`product_id`, `category_id`), Foreign Keys to `Products` and `Categories`.

6. **Orders**
   - Stores customer order details (e.g., order date, status, total amount).
   - Relationships: One-to-Many with `Customers`, One-to-One with `Addresses` (shipping address).
   - Constraints: `order_id` (Primary Key), `customer_id` (Foreign Key), `shipping_address_id` (Foreign Key, nullable).

7. **Order_Items**
   - Stores items within an order (e.g., product, quantity, price at purchase).
   - Relationships: One-to-Many with `Orders` and `Products`.
   - Constraints: `order_item_id` (Primary Key), `order_id` (Foreign Key), `product_id` (Foreign Key).

8. **Payments**
   - Stores payment details for each order.
   - Relationships: One-to-One with `Orders`.
   - Constraints: `payment_id` (Primary Key), `order_id` (Foreign Key, Unique).

### Relationships
- **One-to-Many**:
  - `Customers` to `Addresses`: A customer can have multiple addresses.
  - `Customers` to `Orders`: A customer can place multiple orders.
  - `Orders` to `Order_Items`: An order can contain multiple items.
  - `Products` to `Order_Items`: A product can appear in multiple orders.
- **Many-to-Many**:
  - `Products` to `Categories`: Handled via the `Product_Categories` junction table.
- **One-to-One**:
  - `Orders` to `Payments`: Each order has one payment.
  - `Orders` to `Addresses`: Each order is associated with one shipping address.

### Constraints
- **Primary Keys**: Ensure unique identification of records.
- **Foreign Keys**: Enforce referential integrity with `ON DELETE CASCADE` or `ON DELETE RESTRICT` where appropriate.
- **Unique Constraints**: Ensure unique email addresses for customers and unique category names.
- **NOT NULL**: Enforce mandatory fields.
- **ENUM**: Restrict values for fields like `status` in `Orders` and `method` in `Payments`.

## Files
- **e_commerce.sql**: Contains the SQL statements to:
  - Create the `e_commerce` database.
  - Define all tables with their columns, data types, and constraints.
  - Establish relationships using Foreign Keys.

## Setup Instructions
1. Ensure MySQL is installed and running on your system.
2. Open the MySQL client or a tool like MySQL Workbench.
3. Execute the `e_commerce.sql` script to create the database and tables:
   ```bash
   mysql -u <username> -p < e_commerce.sql
