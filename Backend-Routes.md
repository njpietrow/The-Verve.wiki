# HTML
* `GET /` - `StaticPagesController#root`

# API Endpoints

## `users`
* `GET /api/users` - returns the user's information when logging in
* `POST /api/users`- create account

## `session`
* `POST /api/session` - create new user session
* `DELETE /api/session` - delete current user session

## `cart_items`
* `POST /api/cart_items` - create a cart item
* `DELETE /api/cart_items/:id` - delete a cart item

## `products`
* `GET /api/products` - returns all products
* `GET /api/products/:id` - returns a single product and relevant reviews and like counts by association

## `reviews`
* `POST /api/reviews/` - create a review