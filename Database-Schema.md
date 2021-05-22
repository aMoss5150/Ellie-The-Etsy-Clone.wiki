## Users

| name           | type      | details          |
|----------------|-----------|------------------|
| id             | int       | pk, increment    |
| username       | varchar   | not null, unique |
| email          | varchar   | not null, unique |
| hashedPassword | varbinary | not null         |
| created_at     | timestamp |                  |
| updated_at     | timestamp |                  |

## Products

| name                | type      | details          |
|---------------------|-----------|------------------|
| id                  | int       | pk, increment    |
| product_name        | varchar   | not null, unique |
| price               | int       | not null         |
| labor_estimate      | int       | not null         |
| image_url           | varchar   | not null         |
| product_type        | varchar   | not null         |
| product_description | text      | not null         |
| created_at          | timestamp |                  |
| updated_at          | timestamp |                  |

## Reviews

| name        | type      | details       |
|-------------|-----------|---------------|
| id          | int       | pk, increment |
| description | text      | not null      |
| user_id     | int       | not null      |
| product_id  | int       | not null      |
| created_at  | timestamp |               |
| updated_at  | timestamp |               |

### Ref: Reviews.user_id > Users.id
### Ref: Reviews.product_id > Products.id

