# Learning Log – Vipsa Patel

## Day 1 – Wed 16 Dec 2026

**What I learned:** SQLBolt lessons 1–3 (SELECT, WHERE). Solved 3 LeetCode SQL 50 problems without AI.

**Where I'm lacking:** Solving these three Leetcode problems made me realize just how much practice one needs to do. While solving these questions , I understood what I needed to find but I didn't understand which operators I needed to apply at which place, I got confused, but then solving it made sense. But I still have a long way to go, so ALL THE BEST TO ME! 

**retail.db first look:**
- Unique customers: 5942
- Rows with no customer ID: 243007
- Cancelled invoice rows: 19494
- Top country: United Kingdom

**Column notes:**
- invoice: the order (bill) number. One order can have many rows, one per product. If it starts with "C", the order was cancelled.
- stock_code: the product's code. Usually 5 digits; some have a letter at the end (e.g. 79323P).
- description: the product's name, e.g. "WHITE CHERRY LIGHTS". Some rows may be blank.
- quantity: how many units were bought in that row. Negative numbers usually mean a return or cancellation.
- invoice_date: the date and time of the order (Dec 2009 – Dec 2011).
- price: price of ONE unit, in pounds (£). Revenue for a row = quantity × price.
- customer_id: the customer's number. Some rows are empty (NULL), so we don't know who bought them.
- country: where the customer lives. Most are from the United Kingdom.

## Day 2 – Thu 17 Dec 2026

**What I learned:** SQLBolt lessons 4–6 (DISTINCT, ORDER BY, LIMIT, JOINs). LeetCode SQL 50: now 6/50, including my first JOIN problem (LEFT JOIN keeps rows even when there's no match).

**What was hard:** The confusion still remains , that which operator to use in which query, and today was choosing between JOIN and LEFT JOIN

**Built:** customers table in retail.db – one row per customer (5,942 rows), with country, first purchase date and total orders. Saved the SQL as sql/01_create_customers.sql in Retail-Business-Health.

**Other:** 1Rivet HR replied – current batch full, added to their database for future openings. Thanked Sangam sir.

**Tomorrow:** SQL 50 problems 7–9, CTEs (WITH).