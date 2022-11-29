# Backend Routes

##HTML

+ `GET /` - `StaticPagesController#root`

### `users`
+ `GET /api/users` - returns the user show page displaying user info such as saved restaurants and comments.
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `restaurant`
+ `GET /api/restaurants` - returns data of all restaurants
+ `GET /api/restaurant` - returns specific restaurant 

