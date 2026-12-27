# Step 5. Evaluate the Model

## 5.1. Testing the Model with Queries

To evaluate our MongoDB data model, we selected the three most important operations from Step 1 and prepared MongoDB queries for them.

These queries demonstrate how our model supports the marketplace's main read and write operations. The queries are designed to match the sample documents and collection structures defined in Step 3 and optimized in Step 4.

### Operation 1 — Open a Product Page

**Type:** Read  
**Frequency:** Approximately 200,000 times per day  
**Requirement:** Response time below 100 ms.

When a customer opens a product page, the application needs to retrieve the product information together with the seller's store name.

Since we applied the Extended Reference Pattern, the `seller_store_name` field is already stored inside the product document.

**MongoDB Query:**

```javascript
db.products.findOne({
  _id: ObjectId("65a123456789012345678902")
})
```

This query retrieves the product document using its `_id`.

The application receives the product information, including its name, description, price, stock quantity, and seller's store name, in a single read operation.

The default `_id` index supports efficient document retrieval. No additional read or `$lookup` to the `sellers` collection is required to display the store name.

### Operation 2 — Search Products by Category and Price

**Type:** Read  
**Frequency:** Approximately 100,000 times per day  
**Requirement:** Response time below 200 ms.

Customers can search for products by selecting a category and specifying a price range.

For example, a customer wants to find active electronic products priced between 300,000 and 700,000 KZT.

**MongoDB Query:**

```javascript
db.products.find({
  category: "Electronics",
  price: {
    $gte: NumberDecimal("300000.00"),
    $lte: NumberDecimal("700000.00")
  },
  status: "active"
})
```

The query uses the following operators:

- `$gte`: Matches values greater than or equal to the specified minimum.
- `$lte`: Matches values less than or equal to the specified maximum.

The query is supported by the compound index:

```javascript
db.products.createIndex({
  category: 1,
  price: 1
})
```

The index helps MongoDB filter products by category and price range. The additional `status` condition filters out inactive products.

This design supports the frequent product search operation without requiring a full collection scan in typical indexed query execution.

### Operation 3 — Place an Order

**Type:** Write  
**Frequency:** Approximately 2,200 orders per day  
**Requirement:** Orders must be reliably stored and must not be lost after successful confirmation.

Placing an order involves changes to multiple collections:

1. Decrease the product's `stock_quantity` in `products`.
2. Create a new order document in `orders`.
3. Remove the purchased product from the customer's cart in `carts`.

These operations must be performed consistently. We use a MongoDB multi-document transaction to ensure that either all changes are committed or the transaction is aborted.

The following example demonstrates one seller-specific order containing one product.

**MongoDB Transaction:**

```javascript
const session = db.getMongo().startSession();
const marketplace = session.getDatabase("marketplace");

session.startTransaction({
  writeConcern: { w: "majority" }
});

try {
  // 1. Decrease product stock
  const stockUpdate = marketplace.products.updateOne(
    {
      _id: ObjectId("65a123456789012345678902"),
      seller_id: ObjectId("65a123456789012345678901"),
      stock_quantity: { $gte: NumberInt(2) }
    },
    {
      $inc: { stock_quantity: NumberInt(-2) }
    },
    { session }
  );

  if (stockUpdate.matchedCount !== 1) {
    throw new Error("Product not found or insufficient stock");
  }

  // 2. Create the order
  marketplace.orders.insertOne(
    {
      _id: ObjectId("65a123456789012345678906"),
      customer_id: ObjectId("65a123456789012345678903"),
      seller_id: ObjectId("65a123456789012345678901"),
      items: [
        {
          product_id: ObjectId("65a123456789012345678902"),
          product_name: "Samsung Galaxy S25",
          unit_price: NumberDecimal("650000.00"),
          quantity: NumberInt(2),
          subtotal: NumberDecimal("1300000.00")
        }
      ],
      total_amount: NumberDecimal("1300000.00"),
      shipping_address: {
        street: "Abay Avenue 10",
        city: "Astana",
        postal_code: "010000",
        country: "Kazakhstan"
      },
      order_status: "pending",
      payment_status: "pending",
      created_at: new Date()
    },
    { session }
  );

  // 3. Remove the purchased product from the cart
  const cartUpdate = marketplace.carts.updateOne(
    {
      customer_id: ObjectId("65a123456789012345678903"),
      items: {
        $elemMatch: {
          product_id: ObjectId("65a123456789012345678902"),
          quantity: NumberInt(2)
        }
      }
    },
    {
      $pull: {
        items: {
          product_id: ObjectId("65a123456789012345678902"),
          quantity: NumberInt(2)
        }
      }
    },
    { session }
  );

  if (cartUpdate.matchedCount !== 1) {
    throw new Error("Cart not found or cart contents changed");
  }

  // Commit all changes
  session.commitTransaction();

} catch (error) {
  session.abortTransaction();
  throw error;

} finally {
  session.endSession();
}
```

The transaction uses `writeConcern: { w: "majority" }` to request acknowledgment from a majority of replica set members.

If the product is unavailable, the cart does not contain the expected item, or another operation fails, the transaction is aborted. This prevents partial database updates.

If a customer purchases products from multiple sellers in one checkout, the application creates separate seller-specific order documents. The checkout logic must process all relevant products and orders consistently.

**Note:** Payment processing is handled separately from this database transaction. A successful database transaction does not automatically mean that an external payment has been completed.

## 5.2. Comparison with Relational Database Design

Our marketplace could also be implemented using a relational database such as PostgreSQL or MySQL.

A relational design would typically use separate tables for entities and relationships, while our MongoDB design uses documents, embedded arrays, and references.

| Relational Database (SQL) | MongoDB |
|---|---|
| Tables | Collections |
| Rows | Documents |
| Columns | Fields |
| Foreign Keys | ObjectId References |
| JOIN | `$lookup` |
| Junction tables | Embedded documents or separate collections |
| Normalized records | Embedded and referenced documents |

In a relational design, `CartItem` and `OrderItem` would normally be represented as separate tables or line-item tables linked to their parent records.

In our MongoDB design, these entities are embedded inside their parent documents.

### Why Did Seven ERD Entities Become Five MongoDB Collections?

Our conceptual ERD contains seven entities:

- Sellers
- Products
- Customers
- Carts
- CartItem
- Orders
- OrderItem

However, our MongoDB CRD contains only five collections:

- `sellers`
- `products`
- `customers`
- `carts`
- `orders`

The difference is that `CartItem` and `OrderItem` are embedded documents rather than independent collections.

We made this decision because cart items are usually read together with their cart, and order items are usually read together with their order.

Embedding these related documents allows the application to retrieve the parent document and its contents in a single read operation.

The remaining entities are stored in separate collections because they are accessed independently or are shared across multiple documents.

Therefore, our MongoDB model follows the application's access patterns rather than directly converting every ERD entity into a separate collection.

## 5.3. Advantages and Disadvantages of Our Model

Our MongoDB design provides several advantages, but it also introduces certain trade-offs.

### Advantages

**1. Single-Document Reads**

Embedded cart items and order items can be retrieved together with their parent documents.

For example, the application can retrieve a customer's cart and its contents using one query.

**2. Improved Read Performance**

The Extended Reference Pattern stores `seller_store_name` inside product documents. This avoids an additional read or `$lookup` when displaying the seller's store name on a product page.

**3. Precomputed Values**

The Computed Pattern stores `subtotal` and `total_amount` inside order documents.

The application does not need to recalculate the total amount every time a customer or seller views an order.

**4. Atomic Single-Document Updates**

MongoDB guarantees atomicity for updates to a single document.

For example, updating the quantity of an item inside a cart document is atomic.

For checkout operations that modify multiple documents, we use multi-document transactions.

**5. Flexible Document Structure**

MongoDB supports embedded objects and arrays, allowing us to represent shopping carts and orders naturally within individual documents.

### Disadvantages

**1. Data Duplication**

Some information is stored in multiple documents.

For example:
- `seller_store_name` is copied from `sellers` into `products`.
- `product_name` and `unit_price` are copied from `products` into `orders`.
- `subtotal` and `total_amount` are stored as computed values.

This increases document size and storage requirements.

**2. Consistency Management**

When a seller changes their store name, the application must update the copied `seller_store_name` values in the related product documents.

The application must also ensure that computed order values remain consistent with their corresponding order items.

**3. More Complex Multi-Document Updates**

Checkout modifies multiple collections: `products`, `orders`, and `carts`.

These operations require additional transaction logic to prevent partial updates.

**4. Application-Managed References**

MongoDB ObjectId references do not automatically provide foreign-key constraints like relational databases.

The application must ensure that referenced sellers, customers, and products exist and that related data remains consistent.

## 5.4. Final Design Approach

We chose **A Bit of Both** as our overall data modeling approach.

Our design balances read performance, data consistency, storage requirements, and implementation complexity.

We use referencing for relationships where documents are accessed independently or shared across multiple parents:

- Products reference sellers through `seller_id`.
- Orders reference customers through `customer_id`.
- Orders reference sellers through `seller_id`.
- Carts reference customers through `customer_id`.
- Cart items and order items reference products through `product_id`.

We use embedding when related information is usually accessed together:

- Cart items are embedded inside `carts`.
- Order items are embedded inside `orders`.

We also apply selective data duplication through the Extended Reference and Computed Patterns to improve frequently executed read operations.

We did not choose the simplest possible model because it could require additional reads and calculations. We also did not choose a fully performance-oriented model because extensive duplication would make updates and consistency management more complex.

**A Bit of Both** is therefore the most suitable approach for our multi-seller marketplace because it provides efficient reads for common operations while keeping the data model manageable as the system grows.
