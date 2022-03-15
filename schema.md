## `users`

|   column name     |   data type |         details       |
|:------------------|:------------|:----------------------|
| `id`              | integer     | not null, primary key |
| `username`        | string      | not null, indexed     |
| `password_digest` | string      | not null              |
| `session_token`   | bigInt      | not null, indexed     |
| `cart_id`         | integer     | foreign key, indexed  |
| `review_id`       | integer     | foreign key, indexed  |
| `timestamps`      | datetime    | not null              |

* index on `username`, unique: true 
* index on `session_token`, unique: true 
* index on `cart_id`, unique: true 
* index on `review_id`, unique: true
* `cart_id` foreign key referencing `carts` table primary key
* `review_id` foreign key referencing `reviews` table primary key
 
---

## `cart_items` join table

|  column name | data type | details               |
|:-------------|:----------|:----------------------|
| `id`         | integer   | not null, primary key |
| `user_id`    | integer   | not null, foreign key |
| `product_id` | integer   | not null, foreign key |

* index on `user_id`, unique: true 
* index on `product_id`, unique: true 
* `user_id` foreign key referencing `user` table primary key
* `product_id` foreign key referencing `products` table primary key

----

## `likes` join table

|  column name | data type | details               |
|:-------------|:----------|:----------------------|
| `id`         | integer   | not null, primary key |
| `user_id`    | integer   | not null, foreign key |
| `review_id`  | integer   | not null, foreign key |
| `dislike`    | boolean   | not null              |

* index on `user_id`, unique: true 
* index on `review_id`, unique: true 
* `user_id` foreign key referencing `user` table primary key
* `review_id` foreign key referencing `review` table primary key

----


## `products`

|   column name  | data type |        details        |
|:---------------|:----------|:----------------------|
| `id`           | integer   | not null, primary key |
| `product_name` | string    | not null              |
| `ingredients`  | string.   | not null              |
| `bag_size`     | string    | not null              |
| `grind`        | string    | not null              |
| `description`  | text      | not null              |
| `roast_level`  | integer   | not null              |
| `farm_story`   | text      | not null              |
| `review_id`    | integer   | foreign key, indexed  |
| `cart_id`      | integer   | foreign key, indexed  |
| `timestamps`   | datetime  | not null              |

* index on `cart_id`, unique: true 
* index on `review_id`, unique: true 
* `review_id` foreign key referencing `reviews` table primary key
* `cart_id` foreign key referencing `carts` table primary key

----

## `reviews`

|  column name  | data type |        details        |
|:--------------|:----------|:----------------------|
| `id`          | integer   | not null, primary key |
| `title`       | string    | not null              |
| `body`        | text      | not null              |
| `stars`       | integer   | not null, indexed     |
| `reviewer_id` | integer   | foreign key, indexed  |
| `product_id`  | integer   | foreign key, indexed  |
| `timestamps`  | datetime  | not null              |

* index on `stars`, unique: true 
* index on `reviewer_id`, unique: true 
* index on `product_id`, unique: true 
* `reviewer_id` foreign key referencing `users` table primary key
* `product_id` foreign key referencing `products` table primary key
