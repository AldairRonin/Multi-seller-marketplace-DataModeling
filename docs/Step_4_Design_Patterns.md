# Step 4. Design Patterns

> **Project:** Multi-seller Marketplace (Assignment 3 — Data Modeling)

---

## 4.1. Extended Reference: Store Name in `products`

**Problem:** The product page shows the seller's store name, so **Operation 1** (`200,000/day`) needs two queries: one to `products` and one to `sellers`.

### Before

```json
{
  "_id": { "$oid": "65a123456789012345678902" },
  "seller_id": { "$oid": "65a123456789012345678901" },
  "name": "Samsung Galaxy S25",
  "description": "256GB smartphone",
  "category": "Electronics",
  "price": { "$numberDecimal": "650000.00" },
  "stock_quantity": { "$numberInt": "15" },
  "status": "active"
}
```

### After

```json
{
  "_id": { "$oid": "65a123456789012345678902" },
  "seller_id": { "$oid": "65a123456789012345678901" },
  "seller_store_name": "TechHub KZ",
  "name": "Samsung Galaxy S25",
  "description": "256GB smartphone",
  "category": "Electronics",
  "price": { "$numberDecimal": "650000.00" },
  "stock_quantity": { "$numberInt": "15" },
  "status": "active"
}
```

- **Improved operation:** **Operation 1** becomes a single read from `products`.
- **Price (trade-off):** The store name is duplicated in about 100 products per seller. When a seller renames the store, all of them must be updated. We assume this happens rarely.

```javascript
db.products.updateMany(
  { seller_id: ObjectId("65a123456789012345678901") },
  { $set: { seller_store_name: "TechHub Kazakhstan" } }
)
```

> To support this update, we add the index `{ seller_id: 1 }` to `products`.

---

## 4.2. Computed: Order Total

**Problem:** Order history and the seller's order list show the total of each order. Without a stored value, it is recalculated from `items` on every read.

### Before

```json
{
  "_id": { "$oid": "65a123456789012345678905" },
  "items": [
    {
      "unit_price": { "$numberDecimal": "650000.00" },
      "quantity": { "$numberInt": "1" }
    }
  ]
}
```

### After

```json
{
  "_id": { "$oid": "65a123456789012345678905" },
  "items": [
    {
      "unit_price": { "$numberDecimal": "650000.00" },
      "quantity": { "$numberInt": "1" },
      "subtotal": { "$numberDecimal": "650000.00" }
    }
  ],
  "total_amount": { "$numberDecimal": "650000.00" }
}
```

*Only the fields relevant to this pattern are shown.*

- **Improved operations:** **Operations 7** (`5,000/day`) and **9** (`2,000/day`) read the total directly. It is calculated once, during **Operation 3**.
- **Price (trade-off):** The stored values duplicate information that can be derived from `items`. If `items` are changed, `subtotal` and `total_amount` must be updated in the same write. In our design, `items` do not change after the order is placed.
