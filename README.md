# 📖 Data Fundamentals: Admin & User Roles in My Online Beauty Shop Database

<div align="center"> 
  <img width="310" height="250" alt="Supabase Logo" src="https://github.com/user-attachments/assets/20661293-a214-4004-9042-657102fb0710" /> 
  <br/> 
  <h3><b>Data Fundamentals Project</b></h3> 
</div>

## 📗 Table of Contents

- [📖 About the Project](#about-project)
- [🛠 Built With](#built-with)
- [🚀 Live Demo](#live-demo)
- [💻 Getting Started](#getting-started)
- [🗃 Database Schema](#database-schema)
- [💾 SQL Policies & Functions](#sql-policies)
- [🛡 Security Notes](#security-notes)
- [👥 Authors](#authors)
- [🔭 Future Features](#future-features)
- [🤝 Contributing](#contributing)
- [⭐️ Show your support](#support)
- [🙏 Acknowledgements](#acknowledgements)
- [❓ FAQ](#faq)
- [📝 License](#license)

## 📖 About the Project <a name="about-project"></a>

This project models an **Online Beauty Shop Database** using **Supabase (PostgreSQL)** while demonstrating **Admin and User Roles** with **Row Level Security (RLS)**.

It showcases:

✅ PostgreSQL tables for customers, products, and orders  
✅ UUID-based authentication via Supabase Auth  
✅ RLS policies that enforce least privilege access  
✅ Admin vs Regular User privileges  
✅ A custom SQL function for admin-only actions (delete order)  
✅ Documented roles, queries, and outputs  

## 🛠 Built With <a name="built-with"></a>

- Supabase Dashboard – database + authentication  
- PostgreSQL – relational database engine  
- SQL Policies & Functions – access control rules  

## 🚀 Live Demo <a name="live-demo"></a>

- Supabase Console  

## 💻 Getting Started <a name="getting-started"></a>

### Prerequisites

- Supabase account  
- Basic SQL and PostgreSQL knowledge  
- Git installed  

### Setup

```bash
git clone https://github.com/mwender486/my-online-beauty-shop-sql.git
cd my-online-beauty-shop-sql
```

In **Supabase SQL Editor**:

1. Create tables using `schema.sql`  
2. Enable Row Level Security (RLS)  
3. Apply user & admin policies below  

## 🗃 Database Schema <a name="database-schema"></a>

```sql
-- Create customers table
CREATE TABLE customers (
  id SERIAL PRIMARY KEY,
  full_name TEXT NOT NULL,
  email TEXT UNIQUE NOT NULL,
  phone_number TEXT
);

-- Create products table
CREATE TABLE products (
  id SERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  category TEXT,
  price NUMERIC(8,2) NOT NULL,
  in_stock BOOLEAN DEFAULT true
);

-- Create orders table
CREATE TABLE orders (
  id SERIAL PRIMARY KEY,
  customer_id INT REFERENCES customers(id),
  product_id INT REFERENCES products(id),
  order_date TIMESTAMP DEFAULT now()
);
```

### 📦 Sample Data

```sql
-- Insert sample customers
INSERT INTO customers (full_name, email, phone_number) VALUES
  ('Sophia Njeri', 'sophia@example.com', '0712000001'),
  ('Lilian Mwangi', 'lilian@example.com', '0712000002'),
  ('Janet Otieno', 'janet@example.com', '0712000003'),
  ('Mary Achieng', 'mary@example.com', '0712000004'),
  ('Becky Wanjiku', 'becky@example.com', '0712000005');

-- Insert sample products
INSERT INTO products (name, category, price, in_stock) VALUES
  ('Shea Butter Lotion', 'Skincare', 1200.00, true),
  ('Matte Lipstick', 'Makeup', 950.00, true),
  ('Aloe Vera Face Wash', 'Skincare', 850.00, false),
  ('Perfume – Rose Essence', 'Fragrance', 1800.00, true),
  ('Nail Polish Set', 'Cosmetics', 600.00, true);

-- Insert sample orders
INSERT INTO orders (customer_id, product_id) VALUES
  (1, 1),
  (2, 2),
  (3, 4),
  (4, 3),
  (5, 5);

```

## 💾 SQL Policies & Functions <a name="sql-policies"></a>

### 🧩 Step 1: Enable RLS
```sql
ALTER TABLE customers ENABLE ROW LEVEL SECURITY;
ALTER TABLE products ENABLE ROW LEVEL SECURITY;
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;

```

### 🧑‍💼 Admin Policies
```sql
CREATE POLICY "Admins can manage all data"
ON customers
FOR ALL
USING (
  EXISTS(SELECT 1 FROM user_roles WHERE user_id = auth.uid() AND role = 'admin')

CREATE POLICY "Admins manage all orders"
ON orders
FOR ALL
USING (
  EXISTS(SELECT 1 FROM user_roles WHERE user_id = auth.uid() AND role = 'admin')
);

CREATE POLICY "Admins manage all products"
ON products
FOR ALL
USING (
  EXISTS(SELECT 1 FROM user_roles WHERE user_id = auth.uid() AND role = 'admin')
);
```

### 👥 User Policies
```sql
CREATE POLICY "Users can view their own orders"
ON orders
FOR SELECT
USING (auth.uid() = customer_id);

CREATE POLICY "Users can insert their own orders"
ON orders
FOR INSERT
WITH CHECK (auth.uid() = customer_id);

CREATE POLICY "Users view products"
ON products
FOR SELECT
USING (auth.role() = 'authenticated');
```

### 🧠 Admin-Only Function
```sql
CREATE OR REPLACE FUNCTION admin_delete_order(order_to_delete INT)
RETURNS VOID
LANGUAGE plpgsql
SECURITY DEFINER
AS $$
BEGIN
  -- Only allow admins to run this function
  IF NOT EXISTS (
    SELECT 1 FROM customers 
    WHERE customer_id = auth.uid() AND role = 'admin'
  ) THEN
    RAISE EXCEPTION 'Only admins can delete beauty orders';
  END IF;

  DELETE FROM orders WHERE order_id = order_to_delete;
END;
$$;

```

### 🧩 Example Queries & Outputs
```sql
SELECT c.full_name, p.name AS product, o.quantity, o.total
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
JOIN products p ON o.product_id = p.product_id
WHERE c.customer_id = auth.uid();

UPDATE products 
SET price = 35.99 
WHERE name = 'Aloe vera Face wash';


SELECT admin_delete_order(1);

```

## 🛡 Security Notes <a name="security-notes"></a>

See full explanation of RLS, policies, and function permissions in 👉 `security_notes.md`

## 👥 Authors <a name="authors"></a>

**Ruth Mwende**  
GitHub: [@mwender486](https://github.com/mwender486)  
LinkedIn: [Ruth Mwende](https://linkedin.com/in/ruthmwende)

## 🔭 Future Features <a name="future-features"></a>

- Integrate with Power BI or Supabase Analytics Dashboard  
- Add audit logging for all admin actions  
- Enable product inventory management  

## 🤝 Contributing <a name="contributing"></a>

Open issues or PRs are welcome.

## ⭐️ Show your support <a name="support"></a>

Give a ⭐️ if you like this project!

## 🙏 Acknowledgements <a name="acknowledgements"></a>

- Supabase documentation for RLS and policies  
- PostgreSQL official docs  
- Power BI for analytics inspiration  

## ❓ FAQ <a name="faq"></a>

**Q:** How can I test the policies?  
**A:** Sign in as both user and admin accounts, then test CRUD operations.

**Q:** Can I link to analytics tools?  
**A:** Yes, you can connect Supabase to Power BI or Tableau using PostgreSQL connection strings.

## 📝 License <a name="license"></a>

This project is licensed under the **MIT License**.
