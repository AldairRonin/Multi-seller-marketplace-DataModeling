# Multi-seller-marketplace-DataModeling

# Step 1. Application Workload

> **Project:** Multi-seller Marketplace (Assignment 3 — Data Modeling)  
> **Note:** All figures below are assumptions. Growth is assumed to be **linear** during the year.

---

## System Description

The system is a **multi-seller marketplace** where many sellers offer their products and customers buy them. Customers most often browse and search products, add them to carts, and place orders. Sellers update prices and stock and process the orders for their products.

**Key business priorities:**
- **Fast product pages** for a smooth shopping experience.
- **Zero lost orders** for data integrity and revenue protection.

---

## Data Size Estimate

| Entity | Today | After 1 Year | Avg. Document Size | Reasoning |
| :--- | ---: | ---: | :---: | :--- |
| **Sellers** | 500 | 1,000 | ~2 KB | Number of sellers doubles in a year |
| **Products** | 50,000 | 100,000 | ~2 KB | ~100 products per seller |
| **Customers** | 100,000 | 200,000 | ~1 KB | Customer base doubles in a year |
| **Carts** | 20,000 | 40,000 | ~1 KB | 20% of customers have an active cart (~5 items) |
| **Orders** | 200,000 | 800,000 | ~2 KB | 200,000 existing + 600,000 new (avg. 150,000 customers × 4 orders) |

---

## Operations (Ranked by Importance)

All frequencies are **average daily rates at the end of year 1** (200,000 customers, 20,000 active daily). Peak load is assumed to be **5× the average**.  
*Note: The order rate uses the year-end customer count, while the yearly volume of new orders above uses the average count during the year.*

| # | Operation | Type | Frequency | Basis | Requirement |
| :-: | :--- | :---: | :--- | :--- | :--- |
| **1** | Open a product page | `Read` | 200,000/day *(peak ~12/s)* | 20,000 users × 10 pages | Fast, **< 100 ms** |
| **2** | Search products by category & price | `Read` | 100,000/day *(peak ~6/s)* | 20,000 users × 5 searches | Fast, **< 200 ms** |
| **3** | Place an order | `Write` | 2,200/day | 200,000 customers × 4 ÷ 365 | **Must never be lost** |
| **4** | Add a product to the cart | `Write` | 20,000/day | 20,000 users × 1 | Durable |
| **5** | View the cart | `Read` | 30,000/day | 20,000 users × 1.5 | Fresh prices & stock |
| **6** | Update product price or stock | `Write` | 10,000/day | 1,000 sellers × 10 updates | Fresh data |
| **7** | Seller views incoming orders | `Read` | 5,000/day | 1,000 sellers × 5 views | Fresh data, **< 1 s** |
| **8** | Update order status | `Write` | 6,600/day | 2,200 orders × 3 changes *(confirmed, shipped, delivered)* | Durable |
| **9** | Customer views order history | `Read` | 2,000/day | 10% of 20,000 active users | **< 500 ms** |

> **Ranking rationale:** The ranking reflects both frequency and business value. For example, placing an order is less frequent than adding to the cart, but losing an order costs money.
