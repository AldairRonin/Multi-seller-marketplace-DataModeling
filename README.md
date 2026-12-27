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

**Additional detail for Operation 1:** Opening a product page also includes displaying the seller's store name alongside the product information. Both product details and the seller's store name should be available within the response-time requirement of less than 100 ms.


# Step 2. Mapping Entities and Relationships

## 2.1. Entities

The system contains seven main entities:

1. **Sellers** – stores seller information, including store name, owner name, email, phone number and status.
2. **Products** – stores product information, including seller ID, name, description, category, price, stock quantity and status.
3. **Customers** – stores customer information, including first name, last name, email and phone number.
4. **Carts** – represents customers' active shopping carts.
5. **CartItem** – represents individual products added to shopping carts, including product ID and quantity.
6. **Orders** – stores customer orders, including customer ID, seller ID, total amount, shipping address, order status, payment status and creation date.
7. **OrderItem** – represents individual products within an order, including product ID, product name, unit price, quantity and subtotal.

## 2.2. Relationship Analysis and Design Decisions

### 1. Sellers — Products (One-to-Many)

One seller can offer approximately 100 products, while each product belongs to exactly one seller.

Product information is frequently accessed independently when customers browse or search the marketplace. Seller information is also managed separately and can change independently of product information.

**Decision: Referencing.**

Each product stores a `seller_id` reference to the corresponding seller document. This avoids duplicating seller information across multiple product documents.

### 2. Sellers — Orders (One-to-Many)

One seller can receive many orders. At the end of the first year, the system is expected to process approximately 2,200 orders per day across 1,000 sellers. Each order belongs to exactly one seller.

Orders are accessed and processed independently by sellers. Order information changes during order processing, while seller information changes independently.

**Decision: Referencing.**

Each order stores a `seller_id` reference to the seller document. Embedding orders inside seller documents would create continuously growing arrays and unnecessarily large documents.

### 3. Customers — Orders (One-to-Many)

One customer can place multiple orders. We estimate approximately four orders per customer per year. Each order belongs to exactly one customer.

Customers and their orders are not always accessed together. Customers may browse products or update their profiles without accessing their order history. Orders are also updated independently during processing.

**Decision: Referencing.**

Each order stores a `customer_id` reference to the customer document. This allows customer and order information to be accessed and managed separately.

### 4. Customers — Carts (One-to-Zero-or-One)

Each customer can have zero or one active cart, and each cart belongs to exactly one customer.

Cart information is frequently accessed and updated independently when customers add or remove products. Customer profile information does not need to be updated whenever the cart changes.

**Decision: Referencing.**

Each cart stores a `customer_id` reference to the customer document. This keeps frequently changing cart information separate from customer profile information.

### 5. Carts — CartItems (One-to-Many)

One cart contains approximately five items on average. Each cart item belongs to exactly one cart.

Cart items are almost always retrieved together with the cart when a customer views its contents. They are not usually queried independently, and their information changes as part of cart operations.

**Decision: Embedding.**

Cart items are stored as an embedded array inside the cart document. This allows the application to retrieve the cart and its contents in a single read operation.

### 6. Products — CartItems (Many-to-Many)

One product can appear in multiple customers' carts, while one cart can contain multiple products.

Product information is accessed independently through product pages and search operations. Prices and stock quantities can also change independently of individual carts.

**Decision: Referencing.**

Each embedded cart item stores a `product_id` reference to the corresponding product document, together with the requested quantity. This avoids duplicating the complete product information in multiple carts.

### 7. Orders — OrderItems (One-to-Many)

One order contains multiple order items. For the initial model, we assume that an order normally contains a relatively small number of product items. Each order item belongs to exactly one order.

Order items are always needed when an order is viewed. They are created and retrieved together with the order, and their purchase information should remain consistent after the order is placed.

**Decision: Embedding.**

Order items are stored as an embedded array inside the order document. This allows the complete order and its contents to be retrieved in a single operation.

### 8. Products — OrderItems (Many-to-Many)

One product can appear in multiple orders, while one order can contain multiple products.

Products are queried and updated independently. Their current prices may change after an order has been placed. However, historical order information must preserve the price and product name at the time of purchase.

**Decision: Referencing with Extended Information.**

Each embedded order item stores a `product_id` reference to the product document. It also stores a copy of `product_name` and `unit_price` to preserve the original purchase information. The subtotal is calculated from the purchase-time unit price and quantity.

## 2.3. Summary of Referencing and Embedding Decisions

The design combines referencing and embedding according to the application's workload.

**Referencing is used for:**
- Products → Sellers
- Orders → Sellers
- Orders → Customers
- Carts → Customers
- CartItems → Products
- OrderItems → Products

**Embedding is used for:**
- CartItems inside Carts
- OrderItems inside Orders

CartItem and OrderItem are conceptual entities in the ERD, but they are not separate MongoDB collections in the CRD. They are embedded structures inside their parent documents.

This approach keeps frequently accessed data together while avoiding duplication of complete product, seller and customer documents.

## 2.4. Estimated Number of Related Objects

The following estimates describe the expected number of related objects in the marketplace system. These values are based on the workload assumptions from Step 1.

| Relationship | Approximate Number of Related Objects |
|---|---|
| One Seller → Products | Approximately 100 products per seller |
| One Seller → Orders | Approximately 800 orders per seller in total after one year |
| One Customer → Orders | Approximately 4 orders per year |
| One Customer → Carts | 0 or 1 active cart per customer |
| One Cart → CartItems | Approximately 5 items per cart |
| One Product → CartItems | 0 to many cart items |
| One Order → OrderItems | Approximately 1–5 items per order (assumption) |
| One Product → OrderItems | 0 to many order items |

**Additional assumptions:**

- The number of products and orders may vary between sellers.
- The average of 2.2 orders per seller per day assumes an even distribution of orders among 1,000 sellers. Actual distribution may differ.
- The estimated 1–5 items per order is a working assumption because the exact average was not specified in Step 1.
- A product can appear in multiple customers' carts and in multiple orders.
- A customer can have only one active cart at a time.

## Documentation

- [ERD Diagram](docs/ERDv2.png)
- [CRD Diagram](docs/CRDv4.png)
- [Step 3 — MongoDB Collections](docs/Step_3_MongoDB_Collections_Reviewed.md)
- [Step 4 — Design Patterns](docs/Step_4_Design_Patterns.md)
- [Step 5 — Model Evaluation](docs/Step_5_Model_Evaluation.md)
