# Step 4. Apply Design Patterns

We apply two MongoDB schema design patterns to improve the performance of our multi-seller marketplace. Both patterns address specific problems identified in the application workload from Step 1.

## 4.1. Extended Reference Pattern — Seller Store Name in Products

### Problem

When a customer opens a product page, the application needs to display product information and the seller's store name.

Without the Extended Reference Pattern, the application needs an additional read from the `sellers` collection or a `$lookup` operation to retrieve the store name using `seller_id`.

This affects **Operation 1 — Open a Product Page**, which runs approximately 200,000 times per day and has a response-time requirement of less than 100 ms.

### Before

The product document stores only a reference to the seller.

```json
{
  "_id": {
    "$oid": "65a123456789012345678902"
  },
  "seller_id": {
    "$oid": "65a123456789012345678901"
  },
  "name": "Samsung Galaxy S25",
  "description": "256GB smartphone",
  "category": "Electronics",
  "price": {
    "$numberDecimal": "650000.00"
  },
  "stock_quantity": {
    "$numberInt": "15"
  },
  "status": "active"
}
```

### After

We store a copy of the seller's store name inside the product document while keeping the original `seller_id` reference.

```json
{
  "_id": {
    "$oid": "65a123456789012345678902"
  },
  "seller_id": {
    "$oid": "65a123456789012345678901"
  },
  "seller_store_name": "TechHub KZ",
  "name": "Samsung Galaxy S25",
  "description": "256GB smartphone",
  "category": "Electronics",
  "price": {
    "$numberDecimal": "650000.00"
  },
  "stock_quantity": {
    "$numberInt": "15"
  },
  "status": "active"
}
```

### Improved Operation

**Operation 1 — Open a Product Page (200,000 reads/day).**

The application can retrieve product information and the seller's store name using a single read from the `products` collection. An additional read or `$lookup` to the `sellers` collection is no longer necessary to display the store name.

### Trade-off

The seller's store name is duplicated across the seller's product documents. Based on our workload estimates, each seller has approximately 100 products.

If a seller changes their store name, the application must update the `seller_store_name` field in all associated product documents.

We plan an additional index on `seller_id` to efficiently find all products belonging to a specific seller:

```javascript
db.products.createIndex({ seller_id: 1 })
```

The application can use `updateMany()` to propagate the new store name:

```javascript
db.products.updateMany(
  { seller_id: ObjectId("65a123456789012345678901") },
  { $set: { seller_store_name: "TechHub Kazakhstan" } }
)
```

The seller's original `store_name` and the copied product values must remain consistent. The application can update both within a multi-document transaction.

We assume that store-name changes are relatively rare compared with product page reads. Therefore, the additional storage and maintenance costs are acceptable for our workload.

## 4.2. Computed Pattern — Precomputed Order Totals

### Problem

Customers and sellers frequently view order information, including the total amount.

Without the Computed Pattern, the application would need to calculate each item's subtotal and the total order amount from the `items` array whenever the order is displayed.

This affects:

- **Operation 7 — Seller Views Incoming Orders (5,000 reads/day).**
- **Operation 9 — Customer Views Order History (2,000 reads/day).**

### Before

The initial order design stores product prices and quantities but does not store calculated subtotals or the total order amount.

```json
{
  "_id": {
    "$oid": "65a123456789012345678905"
  },
  "items": [
    {
      "product_name": "Samsung Galaxy S25",
      "unit_price": {
        "$numberDecimal": "650000.00"
      },
      "quantity": {
        "$numberInt": "1"
      }
    },
    {
      "product_name": "Phone Case",
      "unit_price": {
        "$numberDecimal": "10000.00"
      },
      "quantity": {
        "$numberInt": "2"
      }
    }
  ]
}
```

The application must calculate the subtotals and add them together to obtain the total order amount.

### After

We calculate the subtotals and total order amount when the order is created and store these values in the document.

```json
{
  "_id": {
    "$oid": "65a123456789012345678905"
  },
  "items": [
    {
      "product_name": "Samsung Galaxy S25",
      "unit_price": {
        "$numberDecimal": "650000.00"
      },
      "quantity": {
        "$numberInt": "1"
      },
      "subtotal": {
        "$numberDecimal": "650000.00"
      }
    },
    {
      "product_name": "Phone Case",
      "unit_price": {
        "$numberDecimal": "10000.00"
      },
      "quantity": {
        "$numberInt": "2"
      },
      "subtotal": {
        "$numberDecimal": "20000.00"
      }
    }
  ],
  "total_amount": {
    "$numberDecimal": "670000.00"
  }
}
```

The calculations are:

Item subtotal = unit price × quantity.

Total amount = sum of all item subtotals.

The values are calculated once when the order is created instead of being recalculated during every read.

Improved Operations

Operation 7 — Seller Views Incoming Orders (5,000 reads/day).

Sellers can retrieve the stored total amount directly when viewing their incoming orders.

Operation 9 — Customer Views Order History (2,000 reads/day).

Customers can retrieve the stored total amount directly when viewing their previous purchases.

This simplifies read operations and avoids repeated calculations.

Trade-off

The computed fields duplicate information that could be calculated from the items array. This slightly increases document size and requires additional calculation logic during order creation.

If order items are modified, the application must recalculate and update both subtotal and total_amount to prevent inconsistent values.

In our design, order items become immutable after an order is successfully placed. Therefore, computed values do not need to be recalculated during normal order-history reads.

4.3. Summary of Applied Design Patterns

Design Pattern

Collection

Improved Operations

Main Trade-off

Extended Reference

products

Operation 1

Duplicated seller information and update maintenance

Computed

orders

Operations 7 and 9

Additional storage and consistency requirements

Both patterns improve read performance for important marketplace operations. They introduce some data duplication and additional maintenance responsibilities, but these costs are acceptable for our expected workload.
