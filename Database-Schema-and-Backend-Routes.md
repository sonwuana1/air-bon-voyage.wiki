Database Schema
---------------
<img width="987" alt="Screen Shot 2021-07-11 at 10 44 08 AM" src="https://user-images.githubusercontent.com/69067446/125205018-05992a00-e235-11eb-9f83-53490856da41.png">

Backend Routes
--------------

### Users

`GET /api/users/`

-   Returns the information for all users

`GET /api/users/:id`

-   Returns the information for one user

### Sessions

`GET /api/auth/`

-   Returns the information for the logged in user

`POST /api/auth/signup`

-   Signs a new user up

`POST /api/auth/login`

-   Logs in a user

`DELETE /api/auth/`

-   Logs out a user

### Spots

`GET /api/spots/`

-   Returns the information for all spots


`GET /api/spots/:id`

-   Returns the information for one spot


### Bookings

`GET /api/bookings/`

-   Returns all of the user's bookings

`POST /api/bookings/`

-   Creates a new booking

`GET /api/bookings/:id`

-   Returns the information for one booking

`PUT /api/bookings/:id`

-   Edits the information for one booking

`DELETE /api/bookings/:id`

-   Deletes a booking


### Reviews

`GET /api/reviews/`

-   Returns all of the user's reviews

`POST /api/reviews/`

-   Creates a new review

`GET /api/reviews/:id`

-   Returns the information for one review

`PUT /api/reviews/:id`

-   Edits the information for one review

`DELETE /api/reviews/:id`

-   Deletes a review

### Images

`POST /api/images/`

-   Creates a new image

`DELETE /api/images/:id`

-   Deletes an image