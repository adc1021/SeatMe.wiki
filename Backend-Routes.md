# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#root`

### `users`
+ `GET /api/users/:id` - returns the user show page displaying user info such as saved restaurants and comments.
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `restaurant`
+ `GET /api/restaurants` - returns data of all restaurants
+ `GET /api/restaurant/:id` - returns specific restaurant 

### `reviews` 
+ `GET /api/reviews` - returns all reviews associated to a user
+ `GET /api/reviews/:id` - returns specific reviews
+ `POST /api/reviews` - creating a new review
+ `PATCH /api/reviews/:id` - editing/updating a review
+ `DESTROY /api/reviews/:id` - removing a review

### `reservations`


### `saves`
+ `POST /api/saves` - save a restaurant on the user's show page
+ `DELETE /api/saves/:id` - delete a restaurant from the user's saved

