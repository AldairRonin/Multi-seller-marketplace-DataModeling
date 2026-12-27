# Step 3 — Finalize Each Collection

This section defines the structure of the five MongoDB collections used in the multi-seller marketplace. For every collection, it specifies the document fields and BSON types, required fields and constraints, a realistic sample document, planned indexes linked to the application workload, and expected data growth.

## General Design Notes

- MongoDB automatically creates a unique index on `_id` for every collection.
- References such as `seller_id`, `customer_id`, and `product_id` store the `_id` of documents in other collections. MongoDB does not enforce these references as SQL foreign keys; the application must verify that referenced documents exist.
- Required fields and value constraints should be enforced using MongoDB schema validation and/or application-level validation. Business rules that involve multiple fields or documents must be checked by application logic.
- The sample documents below use MongoDB Extended JSON so BSON types such as `ObjectId`, `Decimal128`, `Int32`, and `Date` are visible. In `mongosh`, the corresponding constructors are `ObjectId(...)`, `NumberDecimal(...)`, `NumberInt(...)`, and `ISODate(...)`.
- For consistency, the examples reuse IDs where documents reference one another: seller `...901`, product `...902`, customer `...903`, cart `...904`, and order `...905`.

---

## 3.1. Sellers Collection

### Collection Purpose

The `sellers` collection stores information about marketplace sellers and their stores.

### Fields, BSON Types, and Constraints

| Field | BSON Type | Required | Allowed Values / Constraints |
|---|---|---:|---|
| `_id` | ObjectId | Yes | Automatically generated; unique. |
| `store_name` | String | Yes | Non-empty; 2–100 characters. |
| `owner_name` | String | Yes | Non-empty; 2–100 characters. |
| `email` | String | Yes | Valid email format; must be unique. |
| `phone` | String | No | 7–20 characters; stored as a string to preserve `+`, spaces, hyphens, and leading zeros. |
| `status` | String | Yes | One of: `active`, `inactive`, `suspended`. |
|`seller_store_name`| String | Yes |

### Sample Document

```json
{
  "_id": { "$oid": "65a123456789012345678901" },
  "store_name": "TechHub KZ",
  "owner_name": "Aruzhan Nurlan",
  "email": "contact@techhub.kz",
  "phone": "+7 701 234 56 78",
  "status": "active"
  
}
```

### Operations and Planned Indexes

The `sellers` collection supplies seller information when a product page displays its seller and when the application resolves a seller reference stored in a product or order.

- **Default `_id` index:** Automatically created by MongoDB. It supports retrieving a seller using the `seller_id` reference from a product or order. This is relevant to **Operation 1 — Open product page**, when seller details are displayed.
- **Unique index on `email`:** Enforces the requirement that two seller accounts cannot use the same email address. This is an integrity constraint for seller accounts; email registration or login is not a separately listed operation in the current workload.

```javascript
db.sellers.createIndex(
  { email: 1 },
  { unique: true }
)
```

No other secondary index is planned because the current workload does not specify another frequent seller lookup.

### Growth Check

- Current estimate: approximately **500 sellers**.
- Estimate after one year: approximately **1,000 sellers**.
- Estimated document size: approximately **2 KB**.

Each seller is stored as a separate document. The collection has no embedded arrays, so there is no unbounded array growth to control.

---

## 3.2. Products Collection

### Collection Purpose

The `products` collection stores information about products offered by marketplace sellers.

### Fields, BSON Types, and Constraints

| Field | BSON Type | Required | Allowed Values / Constraints |
|---|---|---:|---|
| `_id` | ObjectId | Yes | Automatically generated; unique. |
| `seller_id` | ObjectId | Yes | Reference to `sellers._id`; the referenced seller must exist. |
| `name` | String | Yes | Non-empty; 1–150 characters. |
| `description` | String | No | Maximum 2,000 characters. |
| `category` | String | Yes | Non-empty string. |
| `price` | Decimal128 | Yes | Greater than 0; monetary values are assumed to be in KZT. |
| `stock_quantity` | Int32 | Yes | 0 or greater. |
| `status` | String | Yes | One of: `active`, `inactive`, `out_of_stock`. |
|`seller_store_name`| String | Yes |

The application must keep `status` consistent with `stock_quantity`. For example, a product with zero available units should not be presented as available for purchase.

### Sample Document

```json
{
  "_id": { "$oid": "65a123456789012345678902" },
  "seller_id": { "$oid": "65a123456789012345678901" },
  "name": "Samsung Galaxy S25",
  "description": "256GB smartphone",
  "category": "Electronics",
  "price": { "$numberDecimal": "650000.00" },
  "stock_quantity": { "$numberInt": "15" },
  "status": "active",
  "seller_store_name": "TechHub"
}
```

### Operations and Planned Indexes

The `products` collection supports product-page retrieval, product search, and seller product updates.

- **Default `_id` index:** Supports **Operation 1 — Open product page** and **Operation 6 — Update product price/stock**, because both operations can retrieve a product by its identifier.
- **Compound index `{ category: 1, price: 1 }`:** Supports **Operation 2 — Search by category and price range**. The category field is used as an equality filter, followed by a price range filter.

```javascript
db.products.createIndex({
  category: 1,
  price: 1
})
```

The order of fields in the compound index matters. This index is designed for queries that filter by category and then by price; it is not intended to replace an index for every possible price-only query.

```javascript

db.products.createIndex({
  seller_id: 1
})
```

This index helps find all products belonging to a specific seller. It supports updating the duplicated seller_store_name field when a seller changes their store name.

### Growth Check

- Current estimate: approximately **50,000 products**.
- Estimate after one year: approximately **100,000 products**.
- Estimated document size: approximately **2 KB**.

Each product is stored as an independent document. The collection has no embedded arrays, so no special array growth control is required.

---

## 3.3. Customers Collection

### Collection Purpose

The `customers` collection stores information about marketplace buyers.

### Fields, BSON Types, and Constraints

| Field | BSON Type | Required | Allowed Values / Constraints |
|---|---|---:|---|
| `_id` | ObjectId | Yes | Automatically generated; unique. |
| `first_name` | String | Yes | Non-empty; 2–100 characters. |
| `last_name` | String | Yes | Non-empty; 2–100 characters. |
| `email` | String | Yes | Valid email format; must be unique. |
| `phone` | String | No | 7–20 characters; stored as a string to preserve `+`, spaces, hyphens, and leading zeros. |

The email field must be unique because one email address should not be used for multiple customer accounts.

### Sample Document

```json
{
  "_id": { "$oid": "65a123456789012345678903" },
  "first_name": "Aidar",
  "last_name": "Nurlanov",
  "email": "aidar@example.com",
  "phone": "+7 701 123 45 67"
}
```

### Operations and Planned Indexes

- **Default `_id` index:** Automatically created by MongoDB. It supports retrieving a customer by identifier when the application needs the customer's record.
- **Unique index on `email`:** Enforces the account uniqueness requirement and can support a lookup by email if registration or login is implemented.

```javascript
db.customers.createIndex(
  { email: 1 },
  { unique: true }
)
```

The current Step 1 workload does not list customer registration or email login as a separate operation. Therefore, this email index is justified primarily by the uniqueness requirement, rather than by one of the nine workload operations.

### Growth Check

- Current estimate: approximately **100,000 customers**.
- Estimate after one year: approximately **200,000 customers**.
- Estimated document size: approximately **1 KB**.

The `customers` collection contains no embedded arrays. Carts and orders are stored in separate collections and reference customers through `customer_id`. No special array growth control is required.

---

## 3.4. Carts Collection

### Collection Purpose

The `carts` collection stores customers' active shopping carts. Each cart embeds its product items because these items are usually accessed together when a customer views the cart.

### Fields, BSON Types, and Constraints

| Field | BSON Type | Required | Allowed Values / Constraints |
|---|---|---:|---|
| `_id` | ObjectId | Yes | Automatically generated; unique. |
| `customer_id` | ObjectId | Yes | Reference to `customers._id`; one active cart per customer. |
| `items` | Array | Yes | Array of embedded item documents; it may be empty. |

Each element inside `items` has the following structure:

| Embedded Field | BSON Type | Required | Allowed Values / Constraints |
|---|---|---:|---|
| `product_id` | ObjectId | Yes | Reference to `products._id`; the referenced product must exist. |
| `quantity` | Int32 | Yes | Integer greater than 0. |

The same `product_id` should appear no more than once in a single cart. When a customer adds the same product again, the application should increase the existing item's `quantity` instead of adding a duplicate item. This rule must be enforced by application logic.

### Sample Document

```json
{
  "_id": { "$oid": "65a123456789012345678904" },
  "customer_id": { "$oid": "65a123456789012345678903" },
  "items": [
    {
      "product_id": { "$oid": "65a123456789012345678902" },
      "quantity": { "$numberInt": "2" }
    }
  ]
}
```

### Operations and Planned Indexes

- **Default `_id` index:** Automatically created by MongoDB for direct cart retrieval by its identifier.
- **Unique index on `customer_id`:** Supports **Operation 4 — Add product to cart** and **Operation 5 — View cart** by locating the customer's active cart. The unique constraint also enforces the design rule of one active cart per customer.

```javascript
db.carts.createIndex(
  { customer_id: 1 },
  { unique: true }
)
```

This index assumes that the `carts` collection stores only active carts. After checkout, the cart is cleared or removed. If the system later needs to keep multiple historical carts in the same collection, this index design must be reconsidered.

### Growth Check

- Current estimate: approximately **20,000 carts**.
- Estimate after one year: approximately **40,000 carts**.
- Estimated document size: approximately **1 KB**.
- Average number of items per cart: approximately **5**.

The `items` array can grow as customers add products. To prevent uncontrolled growth, the design proposes a limit of **50 distinct products per cart**. This is a project design assumption, not a MongoDB default or a value measured in the workload.

MongoDB's maximum BSON document size is **16 MB**. Normal cart documents are expected to remain well below this limit. The application must enforce the proposed item limit.

---

## 3.5. Orders Collection

### Collection Purpose

The `orders` collection stores information about customer purchases.

In this design, **each order belongs to exactly one seller**. If a shopping cart contains products from multiple sellers, the application creates a separate order for each seller.

### Fields, BSON Types, and Constraints

| Field | BSON Type | Required | Allowed Values / Constraints |
|---|---|---:|---|
| `_id` | ObjectId | Yes | Automatically generated; unique. |
| `customer_id` | ObjectId | Yes | Reference to `customers._id`; the referenced customer must exist. |
| `seller_id` | ObjectId | Yes | Reference to `sellers._id`; the referenced seller must exist. |
| `items` | Array | Yes | Non-empty array of embedded order-item documents. |
| `total_amount` | Decimal128 | Yes | Sum of all item subtotals; monetary values are assumed to be in KZT. |
| `shipping_address` | Object | Yes | Embedded delivery-address object, described below. |
| `order_status` | String | Yes | One of: `pending`, `confirmed`, `shipped`, `delivered`, `cancelled`. |
| `payment_status` | String | Yes | One of: `pending`, `paid`, `failed`, `refunded`. |
| `created_at` | Date | Yes | Date and time when the order was created. |

Each element inside `items` has the following structure:

| Embedded Field | BSON Type | Required | Allowed Values / Constraints |
|---|---|---:|---|
| `product_id` | ObjectId | Yes | Reference to `products._id`. |
| `product_name` | String | Yes | Non-empty product name captured at purchase time. |
| `unit_price` | Decimal128 | Yes | Greater than 0; price per unit at purchase time. |
| `quantity` | Int32 | Yes | Integer greater than 0. |
| `subtotal` | Decimal128 | Yes | `unit_price × quantity`. |

The `shipping_address` embedded object contains:

| Embedded Field | BSON Type | Required | Description / Constraints |
|---|---|---:|---|
| `street` | String | Yes | Street and building information. |
| `city` | String | Yes | Delivery city. |
| `postal_code` | String | Yes | Postal code; stored as a string to preserve leading zeros. |
| `country` | String | Yes | Delivery country. |

The application must verify that every product in an order belongs to the seller identified by the order's `seller_id`. MongoDB does not enforce this cross-document relationship automatically.

The status values above are proposed design choices and should be maintained by the application's business logic.

### Why Are `product_name` and `unit_price` Stored Inside Orders?

The order stores `product_name` and `unit_price` to preserve a snapshot of the product information at the time of purchase.

For example:

1. A customer buys a smartphone for 650,000 KZT.
2. The seller later changes the product price to 700,000 KZT.
3. The customer's order history must still show the original purchase price of 650,000 KZT.

This preserves historical order information even when the original product details change. The `product_id` is also stored to retain a reference to the original product in the `products` collection.

### Sample Document

```json
{
  "_id": { "$oid": "65a123456789012345678905" },
  "customer_id": { "$oid": "65a123456789012345678903" },
  "seller_id": { "$oid": "65a123456789012345678901" },
  "items": [
    {
      "product_id": { "$oid": "65a123456789012345678902" },
      "product_name": "Samsung Galaxy S25",
      "unit_price": { "$numberDecimal": "650000.00" },
      "quantity": { "$numberInt": "1" },
      "subtotal": { "$numberDecimal": "650000.00" }
    }
  ],
  "total_amount": { "$numberDecimal": "650000.00" },
  "shipping_address": {
    "street": "Abay Avenue 10",
    "city": "Astana",
    "postal_code": "010000",
    "country": "Kazakhstan"
  },
  "order_status": "confirmed",
  "payment_status": "paid",
  "created_at": { "$date": "2026-12-27T08:30:00Z" }
}
```

### Operations and Planned Indexes

- **Default `_id` index:** Automatically created by MongoDB. It supports **Operation 8 — Update order status**, when the application identifies the order by its `_id`.
- **Compound index `{ seller_id: 1, order_status: 1, created_at: -1 }`:** Supports **Operation 7 — Seller views incoming orders**. It filters orders by seller and status and supports sorting by newest creation date first.

```javascript
db.orders.createIndex({
  seller_id: 1,
  order_status: 1,
  created_at: -1
})
```

- **Compound index `{ customer_id: 1, created_at: -1 }`:** Supports **Operation 9 — Customer views order history**. It finds a customer's orders and sorts them from newest to oldest.

```javascript
db.orders.createIndex({
  customer_id: 1,
  created_at: -1
})
```

Creating an order in **Operation 3 — Place order** is an insert operation; the indexes do not make the insert itself faster. MongoDB must maintain the applicable indexes when a new order is inserted.

### Growth Check

- Current estimate: approximately **200,000 orders**.
- Estimate after one year: approximately **800,000 orders**.
- Estimated document size: approximately **2 KB**.
- Estimated new orders during the year: approximately **600,000**.
- Average daily orders at the end of the year: approximately **2,200**.
- Expected number of items per order: approximately **1–5**, as a design assumption from the relationship analysis.

The `items` array can grow when an order contains multiple products. To prevent uncontrolled growth, the design proposes a maximum of **50 items per order**. This is a project design assumption, not a MongoDB default.

MongoDB's maximum BSON document size is **16 MB**. Normal order documents are expected to remain well below this limit. The application must enforce the proposed item limit when creating an order.

---

## Step 3 — Final Review Checklist

- [x] All five collections have fields and BSON types documented.
- [x] Required fields and allowed values or ranges are specified.
- [x] Each collection has a realistic sample document.
- [x] Planned indexes are connected to relevant workload operations where applicable.
- [x] Unique email indexes are documented as account-integrity constraints.
- [x] Growing arrays in `carts` and `orders` have proposed limits.
- [x] The 16 MB BSON document limit is addressed.
- [x] Reference fields and application-managed referential integrity are explained.

**Implementation note:** This document describes the planned schema. The constraints will only be enforced automatically by MongoDB when appropriate schema validation and indexes are actually created; other business rules must be implemented in application logic.
