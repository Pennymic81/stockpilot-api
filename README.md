# StockPilot API

StockPilot is a production-style inventory management REST API built with Java and Spring Boot. It manages products, prevents duplicate SKUs, supports stock adjustments, identifies low-stock items, and returns consistent validation errors.

## Features

- Create, read, update, and delete products
- Search products by name, SKU, or category
- Pagination and sorting
- Increase or reduce stock safely
- Low-stock reporting with a configurable threshold
- Request validation and duplicate-SKU protection
- Consistent JSON error responses
- H2 in-memory database with demo products
- Integration tests with MockMvc
- GitHub Actions continuous integration
- Multi-stage Docker build

## Technology

- Java 17
- Spring Boot 3.5.16
- Spring Web, Spring Data JPA, and Bean Validation
- H2 Database
- Maven
- JUnit 5 and MockMvc

## Run locally

Requirements: Java 17+ and Maven 3.6.3+.

```bash
git clone https://github.com/Pennymic81/stockpilot-api.git
cd stockpilot-api
mvn spring-boot:run
```

The API runs at `http://localhost:8080`.

## API endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/v1/products` | List products with pagination |
| GET | `/api/v1/products?search=mouse` | Search products |
| GET | `/api/v1/products/{id}` | Get one product |
| GET | `/api/v1/products/low-stock?threshold=5` | List low-stock products |
| POST | `/api/v1/products` | Create a product |
| PUT | `/api/v1/products/{id}` | Replace a product |
| PATCH | `/api/v1/products/{id}/stock` | Adjust stock quantity |
| DELETE | `/api/v1/products/{id}` | Delete a product |

Pagination parameters include `page`, `size`, and `sort`. Example: `/api/v1/products?page=0&size=5&sort=price,desc`.

## Example request

```bash
curl -X POST http://localhost:8080/api/v1/products \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Bluetooth Speaker",
    "sku": "TECH-010",
    "category": "Electronics",
    "price": 35000.00,
    "quantity": 12
  }'
```

Example stock reduction:

```bash
curl -X PATCH http://localhost:8080/api/v1/products/1/stock \
  -H "Content-Type: application/json" \
  -d '{"adjustment": -2}'
```

## Run tests

```bash
mvn test
```

## H2 database console

While the application is running, open `http://localhost:8080/h2-console` and use:

- JDBC URL: `jdbc:h2:mem:stockpilot`
- Username: `sa`
- Password: leave blank

## Run with Docker

```bash
docker build -t stockpilot-api .
docker run -p 8080:8080 stockpilot-api
```

## Project structure

```text
src/main/java/com/pauladekunle/stockpilot/
├── config/       # Demo data configuration
├── product/      # Product entity, repository, service and controller
├── shared/       # API errors and exception handling
└── StockPilotApplication.java
```

## Future improvements

- JWT authentication and role-based access
- PostgreSQL production profile
- Supplier and purchase-order modules
- Audit history for inventory movements

## Author

Paul Michael Adekunle — Computer Science graduate, QA professional, and backend developer.

## License

MIT
