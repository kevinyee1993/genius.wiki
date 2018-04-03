# Frontend Routes

* `/login`
* `/signup`
* `/users/:userId` - user profile
* `/annotations/new` - create an annotation
* `/annotations/show` - shows a single annotation
* `/annotations/annotationId/edit` - allows a single annotation to be edited
* `/comments/new` - create a new comment
* `/comments/show` - shows a single comment
* `/comments/:commentId/edit` - allows a single comment to be edited


# API Endpoints
### users
* `GET /api/users` - user info
* `POST /api/users` - sign up

### Sessions
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### annotations
* `GET /api/annotations` - returns all annotations 
* `GET /api/annotations/:id` - returns a specific annotation
* `POST /api/annotations` - adds an annotation to a track
* `PATCH /api/annotations/:id` - updates an annotation
* `DELETE /api/annotations/:id` - deletes an annotation

### comments
* `GET /api/comments` - returns all comments
* `GET /api/comments/:id` - returns a specific comment
* `POST /api/comments` - adds comment to either a track or an annotation
* `PATCH /api/comments/:id` - updates a comment
* `DELETE /api/comments/:id` - deletes a comment

### upvotes
* `POST /api/upvotes` - adds an upvote to a comment or annotation
* `DELETE /api/upvotes` - removes an upvote

# HTML
* `GET /StaticPagesController#root`
