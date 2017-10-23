# Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /api/users` - sign up
+ `GET /api/users/:id` - user's profile
+ `GET /api/users/:id/library` - user's library


### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `books`
+ `GET /api/books` - book index
+ `GET /api/books/:id` - book show
+ `POST /api/books` - buy a book
+ `DELETE /api/books/:id` - delete a book
+ `GET /api/users/:id` - user's profile

### `reviews`
+ `POST /api/reviews` - create a review
+ `PATCH /api/reviews/:id/edit` - edit a review
+ `DELETE /api/reviews/:id` - delete a review

### `ratings`
+ `POST /api/ratings` - rate a book
+ `PATCH /api/ratings/:id/edit` - edit a rating
+ `DELETE /api/ratings/:id` - delete a rating

Note: reviews and ratings does not include a `GET` route because we will have these routes render the `api/books/show.json.jbuilder` view. See [Sample State](sample-state).

---

## Frontend Routes
+ `/login`
+ `/signup`
+ `/` - homepage
+ `/listener/:userId` - user profile
+ `/books/:bookId` - book show
+ `/library` - current user's library
