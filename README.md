# Luna Backend

REST API for a restaurant menu. Anyone can read the menu, and only administrators can change it.

**Stack:** Java 21, Spring Boot 3.4, Spring Security, Spring Data JPA, JWT, H2

## Features

- Stateless authentication with JWT, with tokens valid for two hours
- Role-based access: admin routes require the `ADMIN` role
- Passwords hashed with BCrypt
- Create, read, update and delete operations for menu items, grouped as `BEVERAGE`, `FOOD` or `DESSERT`

## Getting started

You need JDK 21 or later and Maven.

```bash
git clone https://github.com/CaueGrassi7/luna-backend.git
cd luna-backend
export JWT_SECRET=$(openssl rand -hex 32)
mvn spring-boot:run
```

The API runs at `http://localhost:8080`. It uses an in-memory H2 database, so the data is reset on every restart.

## Endpoints

| Method | Route | Access |
| :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Public |
| `POST` | `/api/auth/login` | Public |
| `GET` | `/api/public/menu` | Public |
| `POST` | `/api/admin/menu` | Admin |
| `GET` | `/api/admin/menu/{id}` | Admin |
| `PUT` | `/api/admin/menu/{id}` | Admin |
| `DELETE` | `/api/admin/menu/{id}` | Admin |

### Example

Log in, then send the returned token in the `Authorization` header:

```bash
curl -X POST http://localhost:8080/api/admin/menu \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Espresso", "description": "Single", "price": 6.5, "category": "BEVERAGE"}'
```

```json
{"id": 1, "name": "Espresso", "description": "Single", "price": 6.5, "category": "BEVERAGE"}
```

## Known limitation

Registration is open and accepts the role in the request, which is convenient for local use. Before any real deployment, creating administrators must be restricted.
