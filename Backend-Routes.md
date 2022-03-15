# HTML
* `GET /` `StaticPagesController#root`

# API Endpoints

## `users`
* `GET /api/users` - returns the user's information when logging in
* `POST /api/users`- create account

## `session`
* `POST /api/session` - create new user session
* `DELETE /api/session` - delete current user session
## `cart_items`
* `GET /api/cart_items/:id` - returns a cart item
* `POST /api/cart_items` - create a cart item
* `PATCH /api/cart_items/:id` - update a cart item
* `DELETE /api/cart_items/:id` - delete a cart item

## `products`
* `GET /api/products` - returns all products
* `GET /api/products/:id` - returns a single product

## `reviews`
* `POST /api/reviews` - create a review
* `GET /api/reviews` - return relevant reviews and like counts by association