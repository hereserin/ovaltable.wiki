# Backend Routes 



## HTML 
* `GET /` `StaticPagesController#root`

## API Endpoints 

### `users`
* `GET /api/users` - user info 
* `POST /api/users` - sign up

### `session`
* `GET /api/session` - login 
* `POST /api/users` - log out 

### `restaurants`
* `POST /api/restaurants` - create new restaurant
* `GET /api/restaurants` - returns index of restaurants filtered by `data`/`params`
* `GET /api/restaurant/:id` - returns a restaurant

### `reservations`
* `GET /api/reservations` - return reservations list filtered by `data`/`params`
* `GET /api/reservations/:id` - return a particular reservations
* `POST /api/reservations` - create a new reservation 
* `PATCH /api/reservations/:id` - edit a reservation
* `DELETE /api/reservations/:id` - cancel a reservation

### `hours_of_operation`
* `GET /api/hours_of_operation` - return hours_of_operation list filtered by `data`/`params`

### `reviews`
* `GET /api/restaurants/:id/reviews` - return reviews list filtered by `data`/`params`
* `POST /api/restaurant/:id/reviews` - post a new review

### `photos`
### `tags`
### `payment_options`
### `cuisine` 
