## StreetEasy clone Backend Routes

## HTML:

`GET /` - StaticPagesController#index

## API Endpoints:

### Listings:

- `GET /api/listings` - shows listings, re: listings search
- `POST /api/listings` - creates a listing
- `PATCH /api/listings/:id` - update an existing listing
- `DELETE /api/listings/:id` - destroy a listing

### Users: 

- `GET /api/users/:id` - show a specific user (include user's listings)
- `POST /api/users` - create a new user
- `PATCH /api/users/:id` - update an existing user
- `DELETE /api/users/:id` - destroy a user

### Favorites:

- `POST /api/favorites/:user_id` - add a favorite to a user
- `DELETE /api/favorites/:id` - destroy a favorite

### Sessions:
- `POST /api/sessions` - new session/login
- `DELETE /api/sessions` - end session/logout
- `GET /api/sessions` - resume session