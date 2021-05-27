## ` users `

| column name       | data type | details                   |
|:------------------|:----------|:--------------------------|
| `id`              | integer   | not null                  |
| `first_name`      | string    | not null                  |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, unique, indexed |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on: `email, unique: true`
* index on: `session_token, unique: true`

## ` products `

| column name | data type | details |
|:-|:-|:-|
| `id` | integer | not null |
| `name` | string | not null |
| `description` | string | not null |
| `price` | integer | not null |
| `seller_id` | integer | not null, unique, indexed |
| `category_id` | integer | not null, unique, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on: `seller_id, unique: true`
* index on: `product_id, unique: true`

## ` cart_items `

| column name | data type | details |
|:-|:-|:-|
| `id` | integer | not null |
| `cart_id` | integer | not null, unique, indexed |
| `product_id` | integer | not null, unique, indexed |
| `quantity` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on: `cart_id, unique: true`
* index on: `product_id, unique: true`

## ` carts `

| column name | data type | details |
|:-|:-|:-|
| `id` | integer | not null |
| `user_id` | integer | not null, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on: `user_id`

## ` reviews `

| column name | data type | details |
|:-|:-|:-|
| `id` | integer | not null |
| `reviewer_id` | integer | not null, unique, indexed |
| `product_id` | integer | not null, unique, indexed |
| `comment` | string | not null |
| `rating` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on: `reviewer_id, unique: true`
* index on: `product_id, unique: true`

## ` category `

| column name | data type | details |
|:-|:-|:-|
| `id` | integer | not null |
| `category_name` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## ` favorites `

| column name | data type | details |
|:-|:-|:-|
| `id` | integer | not null |
| `user_id` | integer | not null, unique, indexed |
| `product_id` | integer | not null, unique, indexed |
| `quantity` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on: `user_id, unique: true`
* index on: `product_id, unique: true`