# Instagram Thrift Store — Database Schema
 
A relational database design for a small Instagram-based store selling **thrifted** and **handmade** products. Supports product management, inventory, orders, payments, and shipping.
 
---
 
## Entities
 
| Entity | Purpose |
|---|---|
| `customer` | Stores buyer details and address |
| `product` | All products (thrifted + handmade) |
| `thriftedProduct` | Extra details for thrifted items (condition, uniqueness) |
| `handmadeProduct` | Extra details for handmade items (material, restock) |
| `inventory` | Tracks available stock per product |
| `orders` | Each order placed by a customer |
| `orderItems` | Junction table — links orders and products |
| `payment` | Payment method and status per order |
| `shipping` | Delivery address and tracking per order |
 
---
 
## Relationships
 
| Relationship | Type |
|---|---|
| customer → orders | One-to-Many |
| orders → orderItems | One-to-Many |
| product → orderItems | One-to-Many |
| product → thriftedProduct | One-to-One |
| product → handmadeProduct | One-to-One |
| product → inventory | One-to-One |
| orders → payment | One-to-One |
| orders → shipping | One-to-One |
 
---
 
## Key Design Notes
 
- `orderItems` is a junction table that solves the many-to-many between orders and products
- A product has either a `thriftedProduct` or `handmadeProduct` record — never both
- Shipping address is stored separately from customer address to support gift orders
- `pincode` is stored as `string` to preserve leading zeros
 
---
