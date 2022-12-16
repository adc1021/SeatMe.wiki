# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users/:id` - returns the user show page displaying user info such as saved restaurants and comments.
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `restaurant`
+ `GET /api/restaurants` - returns data of all restaurants
+ `GET /api/restaurant/:id` - returns specific restaurant 

### `reservations` 
+ `GET /api/reservations` - returns all reservations
+ `GET /api/reservations/id` - returns only the one reservation
+ `POST /api/reservations` - creates new reservation 
+ `DELETE /api/reservations/:id` - destroy reservations
+ `PATCH /api/reservations/:id` - update reservations 



