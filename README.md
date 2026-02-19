# ecommerce-go

A RESTful e-commerce backend API built with Go, featuring order management, product inventory, and transactional stock control.

## Tech Stack

- **Language:** Go
- **Database:** PostgreSQL (via `pgx/v5`)
- **Query Generation:** [sqlc](https://sqlc.dev/)
- **API Testing:** Postman

## Project Structure

```
ecommerce-go/
├── cmd/
│   ├── api.go                 # API entry point
│   └── main.go                # Main entry point
├── internal/
│   ├── adapters/
│   │   └── postgresql/
│   │       ├── migrations/    # Database migration files
│   │       │   ├── 00001_create_orders.sql
│   │       │   └── 20260218045947_create_products.sql
│   │       └── sqlc/          # sqlc-generated DB layer
│   │           ├── db.go
│   │           ├── models.go
│   │           ├── querier.go
│   │           ├── queries.sql
│   │           └── queries.sql.go
│   ├── env/
│   │   └── env.go             # Environment variable config
│   ├── json/
│   │   └── json.go            # JSON read/write helpers
│   ├── orders/
│   │   ├── handlers.go        # HTTP handlers
│   │   ├── service.go         # Business logic
│   │   └── types.go           # Interfaces and request/response types
│   └── products/
│       ├── handlers.go        # HTTP handlers
│       └── service.go         # Business logic
├── .env                       # Environment variables
├── docker-compose.yaml        # Docker setup
├── go.mod
├── go.sum
└── sqlc.yaml                  # sqlc configuration
```

## Getting Started

### Prerequisites

- Go 1.21+
- PostgreSQL
- [sqlc](https://sqlc.dev/) (`go install github.com/sqlc-dev/sqlc/cmd/sqlc@latest`)

### Setup

1. **Clone the repository**

```bash
git clone https://github.com/dhavisiregar/ecommerce-go.git
cd ecommerce-go
```

2. **Set up the database**

Create a PostgreSQL database and run the migrations to set up the schema (tables: `products`, `orders`, `order_items`).

3. **Configure the database connection**

Update your database connection string in `main.go` or via environment variables.

4. **Generate sqlc code**

```bash
sqlc generate
```

5. **Run the server**

```bash
go run main.go
```

The server will start on `http://localhost:8080`.

## API Endpoints

### Products

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/products` | List all products |
| GET | `/products/:id` | Get a product by ID |

### Orders

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/orders` | Place a new order |

## Usage

### Place an Order

**POST** `http://localhost:8080/orders`

**Request Body:**
```json
{
    "customer_id": 42,
    "items": [
        { "product_id": 1, "quantity": 1 },
        { "product_id": 2, "quantity": 5 }
    ]
}
```

**Success Response** `201 Created`:
```json
{
    "id": 1,
    "customer_id": 42,
    "created_at": "2024-01-01T00:00:00Z"
}
```

**Error Responses:**

| Status | Reason |
|--------|--------|
| `400 Bad Request` | Missing or invalid fields |
| `404 Not Found` | Product does not exist |
| `500 Internal Server Error` | Unexpected server error |

## Business Logic

When an order is placed, the service performs the following steps within a **single database transaction**:

1. Validates the request (customer ID and items are required)
2. Creates the order record
3. For each item:
   - Verifies the product exists
   - Checks sufficient stock is available
   - Creates the order item with the current price
   - Deducts the ordered quantity from product stock
4. Commits the transaction — if any step fails, the entire transaction is rolled back automatically

## Database Schema (SQL Queries)

```sql
-- List all products
-- name: ListProducts :many
SELECT * FROM products;

-- Get product by ID
-- name: GetProductByID :one
SELECT * FROM products WHERE id = $1;

-- Create an order
-- name: CreateOrder :one
INSERT INTO orders (customer_id) VALUES ($1) RETURNING *;

-- Create an order item
-- name: CreateOrderItem :one
INSERT INTO order_items (order_id, product_id, quantity, price_cents)
VALUES ($1, $2, $3, $4) RETURNING *;

-- Deduct product stock
-- name: UpdateProductStock :one
UPDATE products
SET quantity = quantity - $2
WHERE id = $1
RETURNING *;
```

## Error Handling

| Error | Description |
|-------|-------------|
| `ErrProductNotFound` | The requested product ID does not exist in the database |
| `ErrProductNoStock` | The product does not have enough stock to fulfill the order |
