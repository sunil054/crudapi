# crudapi

CRUD REST API built with Spring Boot 3, Spring Data JPA and an in-memory H2 database.

## Requirements

- Java 17
- Maven 3.6+

## Run

```bash
mvn spring-boot:run
```

The API starts on http://localhost:8080.

- Swagger UI: http://localhost:8080/swagger-ui.html
- OpenAPI spec: http://localhost:8080/v3/api-docs
- H2 console: http://localhost:8080/h2-console

## Test

```bash
mvn test
```

## Endpoints

| Method | Path                 | Description            |
| ------ | -------------------- | ---------------------- |
| GET    | `/api/products`      | List all products      |
| GET    | `/api/products/{id}` | Get a product by id    |
| POST   | `/api/products`      | Create a product       |
| PUT    | `/api/products/{id}` | Update a product       |
| DELETE | `/api/products/{id}` | Delete a product       |

### Example

```bash
curl -X POST http://localhost:8080/api/products \
  -H 'Content-Type: application/json' \
  -d '{"name":"Keyboard","description":"Mechanical keyboard","price":49.99,"quantity":10}'
```
