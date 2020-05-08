# HTML
    * GET / StaticPagesController root
# API Endpoints
### `users`
* `GET /api/users/:id`     get user information
* `POST /api/users`   sign up a new user
### `session`
* `POST /api/session`  login
* `DELETE /api/session` logout
### `coffees`
* `GET /api/coffees`   get all coffee (optionally filtered by parameters)
* `GET /api/coffees/:id` get a specific coffee by id
### `roasters`
* `GET /api/roasters` get all coffee roaster (optionally filtered by parameters)
* `GET /api/roasters/:id` get a specific roaster by id
### `taste profiles`
* `POST /api/taste_profiles` create a new taste profile
* `GET /api/taste_profiles/:id` get a user's taste profile
* `PATCH /api/taste_profiles/:id` edit a user's taste profile
### `carts`
* `POST /api/carts`    create a new cart
* `DELETE /api/carts`  remove an object from a user's cart
### `cart_items`
* `POST /api/carts`    create a new cart
* `PATCH /api/carts/:id`    create a new cart
* `DELETE /api/carts/:id`  remove an object from a user's cart
