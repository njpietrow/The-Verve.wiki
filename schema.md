## `users`

|   column name     |   data type |         details       |
|:------------------|:------------|:----------------------|
| `id`              | integer     | not null, primary key |
| `email`           | string      | not null, indexed     |
| `first_name`      | string      |                       |
| `last_name`       | string      |                       |
| `password_digest` | string      | not null              |
| `session_token`   | bigInt      | not null, indexed     |
| `timestamps`      | datetime    | not null              |

* index on `email`, unique: true 
* index on `session_token`, unique: true 

 
---

## `cart_items` join table

|  column name | data type | details               |
|:-------------|:----------|:----------------------|
| `id`         | integer   | not null, primary key |
| `quantity`   | integer   | not null              |
| `user_id`    | integer   | foreign key, indexed  |
| `product_id` | integer   | foreign key, indexed  |
| `timestamps` | datetime  | not null              |

* index on `user_id`, unique: true 
* index on `product_id`, unique: true 
* `user_id` foreign key referencing `users` table primary key
* `product_id` foreign key referencing `products` table primary key

----

## `likes` join table

|  column name | data type | details               |
|:-------------|:----------|:----------------------|
| `id`         | integer   | not null, primary key |
| `user_id`    | integer   | foreign key, indexed  |
| `review_id`  | integer   | foreign key, indexed  |
| `dislike`    | boolean   | not null              |
| `timestamps` | datetime  | not null              |

* index on `user_id`, unique: true 
* index on `review_id`, unique: true 
* `user_id` foreign key referencing `users` table primary key
* `review_id` foreign key referencing `reviews` table primary key

----


## `products`

|   column name  | data type |        details        |
|:---------------|:----------|:----------------------|
| `id`           | integer   | not null, primary key |
| `product_name` | string    | not null              |
| `price`        | decimal   | not null              |
| `ingredients`  | string    | not null              |
| `bag_size`     | string    | not null              |
| `grind`        | string    | not null              |
| `description`  | text      | not null              |
| `roast_level`  | integer   | not null              |
| `farm_story`   | text      | not null              |
| `timestamps`   | datetime  | not null              |

----
## `categories`

|   column name  | data type |        details        |
|:---------------|:----------|:----------------------|
| `id`           | integer   | not null, primary key |
| `name`         | string    | not null              |
| `timestamps`   | datetime  | not null              |

----

## `product_categories`

|   column name  | data type |        details        |
|:---------------|:----------|:----------------------|
| `id`           | integer   | not null, primary key |
| `product_id`   | integer   | foreign key, indexed  |
| `category_id`  | integer   | foreign key, indexed  |
| `timestamps`   | datetime  | not null              |

* index on `product_id`
* index on `category_id`
* `product_id` foreign key referencing `products` table primary key
* `category_id` foreign key referencing `categorys` table primary key

----

## `review`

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
