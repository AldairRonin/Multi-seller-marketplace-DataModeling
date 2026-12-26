# Multi-seller-marketplace-DataModelingStep 1. Application workload
Step 1. Application workload
System description

The system is a multi-seller marketplace where many sellers offer their products and customers buy them. Customers most often browse and search products, add them to carts and place orders. Sellers update prices and stock and process the orders for their products. For the business it is important that product pages load fast and that no order is lost.

Data size estimate

All figures are assumptions. Growth is assumed to be linear during the year.

Entity	Today	After 1 year	Size of one document	Reasoning
Sellers	500	1,000	~2 KB	The number of sellers doubles in a year
Products	50,000	100,000	~2 KB	About 100 products per seller
Customers	100,000	200,000	~1 KB	The customer base doubles in a year
Carts	20,000	40,000	~1 KB	20% of customers have an active cart with about 5 items
Orders	200,000	800,000	~2 KB	200,000 existing orders plus 600,000 new ones: an average of 150,000 customers during the year × 4 orders
Operations, ranked by importance

All frequencies are average daily rates at the end of year 1 (200,000 customers, 20,000 of them active each day). Peak load is assumed to be 5 times the average. The order rate uses the year-end number of customers, while the yearly volume of new orders above uses the average number during the year.

#	Operation	Type	Frequency	Basis	Requirement
1	Open a product page	Read	200,000/day (peak ~12/s)	20,000 users × 10 pages	Fast, under 100 ms
2	Search products by category and price	Read	100,000/day (peak ~6/s)	20,000 users × 5 searches	Fast, under 200 ms
3	Place an order	Write	2,200/day	200,000 customers × 4 orders ÷ 365	Must never be lost
4	Add a product to the cart	Write	20,000/day	20,000 users × 1	Durable
5	View the cart	Read	30,000/day	20,000 users × 1.5	Fresh prices and stock
6	Update product price or stock	Write	10,000/day	1,000 sellers × 10 updates	Fresh data
7	Seller views incoming orders	Read	5,000/day	1,000 sellers × 5 views	Fresh data, under 1 s
8	Update order status	Write	6,600/day	2,200 orders × 3 changes (confirmed, shipped, delivered), one status per order	Durable
9	Customer views order history	Read	2,000/day	10% of 20,000 active users	Under 500 ms

The ranking reflects both frequency and business value. For example, placing an order is less frequent than adding to the cart, but losing an order costs money.
