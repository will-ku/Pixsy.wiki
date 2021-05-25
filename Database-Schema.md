## **`users`**

[Untitled](https://www.notion.so/eb00094e12364b6f840c9e77d3f79c1b)

- index on `email, unique: true`
- index on `session_token, unique: true`

## **`products`**

[Untitled](https://www.notion.so/26930812078447b38ba7beed53de5a15)

- `seller_id` references `users`
- index on `seller_id`

## **`cart_items`**

[Untitled](https://www.notion.so/47ba9c6a9f5e472384d04fd93b7fbff8)

- `user_id` references `users`
- `product_id` references `products`
- index on `user_id`
- index on `product_id`

## **`reviews`**

[Untitled](https://www.notion.so/3822a022d45642518a807acf6c9b2667)

- `product_id` references `products`
- `reviewer_id` references `users`
- index on `[:product_id_id, :reviewer_id], unique: true`

## **`favorites`**

[Untitled](https://www.notion.so/c6580f7a1949453b91daad196ff7509b)

- `user_id` references `users`
- `product_id` references `products`
- index on `[:user_id, :product_id], unique: true`