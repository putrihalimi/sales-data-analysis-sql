"""
```markdown query
--- Analisis Data Penjualan dengan SQL (Intermediate)
-- Proyek tantangan untuk mengaplikasikan skill SQL, PostgreSQL
/*🚀 Latar Belakang & Konteks Proyek
Dalam dunia bisnis modern, data penjualan adalah aset berharga. 
Perusahaan menghasilkan data transaksi dalam volume besar setiap harinya. 
Namun, data mentah ini tidak berguna tanpa analisis yang tepat. 
Proyek "Analisis Data Penjualan dengan SQL" mensimulasikan tugas seorang Data Analyst atau Business Intelligence Specialist di dunia nyata. 
Tujuannya adalah untuk mengambil data penjualan mentah, membersihkannya, dan menjawab pertanyaan bisnis kritis menggunakan kueri SQL. 
Proyek ini merupakan portofolio yang sangat bagus karena menunjukkan kemampuan teknis SQL yang kuat—seperti penggunaan JOIN, aggregate functions, filtering, dan pengurutan—yang 
langsung diterapkan pada masalah bisnis nyata. Menyelesaikan proyek ini membuktikan keahlian dalam PostgreSQL dan kemampuan untuk mentransformasi data menjadi wawasan yang dapat ditindaklanjuti.
*/

--- Langkah 1: Membuat Database atau Tabel
-- 1. Buat Database baru (bisa dilakukan via pgAdmin GUI atau perintah berikut di psql)
CREATE DATABASE sales_analysis;

-- 2. Hubungkan ke database sales_analysis
SELECT current_database();

\c sales_analysis

SELECT table_name FROM information_schema.tables
WHERE table_schema = 'public';

-- 3. Buat tabel 'sales' untuk menampung data kita
/*CREATE TABLE sales (
    order_id INT PRIMARY KEY,
    order_date DATE,
    customer_id INT,
    customer_name VARCHAR(100),
    product_id INT,
    product_name VARCHAR(100),
    category VARCHAR(50),
    quantity INT,
    unit_price DECIMAL(10, 2),
    total_sale DECIMAL(12, 2)
);
*/
CREATE SCHEMA public;
CREATE TABLE public.sales (
    order_id INT PRIMARY KEY,
    order_date DATE,
    customer_id INT,
    customer_name VARCHAR(100),
    product_id INT,
    product_name VARCHAR(100),
    category VARCHAR(50),
    quantity INT,
    unit_price DECIMAL(10, 2),
    total_sale DECIMAL(12, 2)
);

INSERT INTO sales (order_id, order_date, customer_id, customer_name,product_id, product_name, category, quantity, unit_price, total_sale)
VALUES 
/*(1, '2025-09-22', 1, 'Salsa', 1, 'Shampoo', 'Bath', 2, 15000, 30000),
(2, '2025-09-22', 3, 'Azzam', 1, 'Shampoo', 'Bath', 1, 15000, 15000),
(3, '2025-09-22', 3, 'Azzam', 2, 'Soap', 'Bath', 5, 2500, 12500),
(4, '2025-09-20', 2, 'Saskia', 1, 'Flour', 'Bake', 5, 18000, 90000),
(5, '2025-09-20', 2, 'Saskia', 2, 'Sugar', 'Bake', 2, 12000, 24000),*/
/*(6, '2025-09-19', 4, 'Bima',   3, 'Milk',     'Dairy',  3, 10000, 30000),
(7, '2025-09-19', 5, 'Rani',   4, 'Cheese',   'Dairy',  2, 25000, 50000),
(8, '2025-09-18', 6, 'Dewi',   5, 'Rice',     'Grain', 10, 12000,120000),
(9, '2025-09-18', 1, 'Salsa',  6, 'Eggs',     'Poultry',12, 2000, 24000),
(10,'2025-09-17', 7, 'Andi',   7, 'Butter',   'Dairy',  1, 18000, 18000);*/
-- Duplikat tanggal & customer (Salsa belanja lagi di tanggal yang sama)
/*(11, '2025-09-22', 1, 'Salsa', 8, 'Toothpaste', 'Bath', 3, 8000, 24000),
-- Duplikat customer lain (Azzam beli lagi di hari berbeda)
(12, '2025-09-25', 3, 'Azzam', 9, 'Detergent', 'Cleaning', 2, 12000, 24000),
-- Quantity nol (retur barang, tidak ada penjualan tercatat)
(13, '2025-10-01', 2, 'Saskia', 2, 'Sugar', 'Bake', 0, 12000, 0),
-- Quantity negatif (retur 1 unit)
(14, '2025-10-05', 4, 'Bima', 3, 'Milk', 'Dairy', -1, 10000, -10000),
-- Pola musiman (akhir tahun, penjualan tinggi Desember)
(15, '2025-12-15', 5, 'Rani', 10, 'Chocolate', 'Snack', 20, 5000, 100000);*/
(16, NULL, 8, 'Lina', 11, 'Juice', 'Drink', 2, 7000, 14000),
(17, '2025-11-05', 9, NULL, 12, 'Cake', 'Bake', 1, 25000, 25000),
(15, '2025-12-15', 10, 'Rizky', 13, 'Candy', 'Snack', 5, 2000, 10000);

SELECT * FROM sales

-- DROP TABLE IF EXISTS sales_analysis.sales;
-- DROP SCHEMA sales_analysis;
-- DROP TABLE IF EXISTS sales;

--- Langkah 2: Memuat Data ke Dalam Tabel
-- Copy data dari file CSV ke dalam tabel 'sales'
COPY public.sales(order_id, order_date, customer_id, customer_name, product_id, product_name, category, quantity, unit_price, total_sale)
TO 'C:/Program Files/PostgreSQL/17/data/sales-data-analysis-sql.csv'
DELIMITER ',' CSV HEADER;

-- Langkah 3: Melakukan Analisis Data dengan Kueri SQL
-- 1. Total Penjualan Keseluruhan
SELECT SUM(total_sale) AS total_revenue FROM sales;

-- 2. 10 Produk Terlaris berdasarkan Quantity Terjual
SELECT product_name, SUM(quantity) AS total_quantity_sold
FROM sales
GROUP BY product_name
ORDER BY total_quantity_sold DESC
LIMIT 10;

-- 3. Total Penjualan per Kategori Produk
SELECT category, SUM(total_sale) AS total_sales
FROM sales
GROUP BY category
ORDER BY total_sales DESC;

-- 4. Tren Bulanan Total Penjualan (Untuk melihat musiman)
SELECT
    EXTRACT(YEAR FROM order_date) AS year,
    EXTRACT(MONTH FROM order_date) AS month,
    SUM(total_sale) AS monthly_sales
FROM sales
GROUP BY year, month
ORDER BY year, month;

-- 5. Pelanggan Terbaik (Top 5 berdasarkan total pembelian)
SELECT customer_name, SUM(total_sale) AS total_spent
FROM sales
GROUP BY customer_name
ORDER BY total_spent DESC
LIMIT 5;

--- Langkah 4: Membersihkan dan Memvalidasi Data (Data Cleaning)
-- Cek adanya nilai NULL di kolom penting
SELECT * FROM sales
WHERE order_id IS NULL OR order_date IS NULL OR customer_name IS NULL;

-- Hapus duplikat (jika ada) berdasarkan order_id
DELETE FROM sales
WHERE ctid NOT IN (
    SELECT MIN(ctid)
    FROM sales
    GROUP BY order_id
);

-- Perbarui nilai yang salah (contoh: jika quantity negatif)
UPDATE sales
SET quantity = 0
WHERE quantity < 0;
--
SELECT * FROM sales
-- Kalau mau benar-benar ada order_id duplikat (buat latihan data cleaning). Jangan jadikan order_id sebagai PRIMARY KEY.
ALTER TABLE sales DROP CONSTRAINT sales_pkey;
-- Lalu kalau perlu, tambahkan kolom baru id SERIAL PRIMARY KEY supaya tetap ada identifier unik:
ALTER TABLE sales ADD COLUMN id SERIAL PRIMARY KEY;
-- Dengan begitu, order_id bisa berulang, jadi query akan jalan;
DELETE FROM sales
WHERE ctid NOT IN (
    SELECT MIN(ctid)
    FROM sales
    GROUP BY order_id
);
SELECT ctid, * FROM sales;
"""
