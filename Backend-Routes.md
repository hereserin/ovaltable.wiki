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
* `GET /api/restaurants/:id/reservations` - return reservations list for a restaurant 
* `GET /api/reservations/:id` - return a particular reservations
* `POST /api/reservations` - create a new reservation 
* `PATCH /api/reservations/:id` - edit a reservation
* `DELETE /api/reservations/:id` - cancel a reservation

### `hours_of_operation`
* `GET /api/hours_of_operation` - return hours_of_operation list filtered by `data`/`params`

### `reviews`
* `GET /api/restaurants/:id/reviews` - return reviews of a restaurant
* `POST /api/restaurants/:id/reviews` - post a new review
* `PATCH /api/reviews/:id` - edit a review
* `DELETE /api/reviews/:id` - delete a review

### `photos`
* `GET /api/restaurants/:id/photos` - returns photos for a restaurant 
* `POST /api/restaurants/:id/photos` - post a photo for a restaurant 
* `DELETE /api/photos/:id - delete a particular photo  

### `tags`
* `GET /api/restaurants/:id/tags` - list all tags for a restaurant 
* `POST /api/restaurants/:id/tags` - add a tag to a restaurant 
* `DELETE /api/tags/:id - delete a tag 

### `payment_options`
* `GET /api/restaurants/:id/payment_options` - list payment options for a restaurant 
* `POST /api/restaurants/:id/payment_options` - add a payment option to a restaurant 
* `DELETE /api/payment_options/:id - delete a specified payment option  

### `cuisine` 
* `GET /api/restaurants/:id/cuisine` - list types of cuisines served at a particular restaurant 
* `POST /api/restaurants/:id/cuisine` - add a cuisine to a restaurant 
* `DELETE /api/cuisine/:id` - delete a specified cuisine (from some restaurant)   

