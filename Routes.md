# Frontend Routes

* `/login`
* `/signup`
* `/users/:user_id` - user profile
* `/annotations/new` - create an annotation
* `/annotations/show` - shows a single annotation
* `/annotations/annotation_id/edit` - allows a single annotation to be edited
* `/comments/new` - create a new comment
* `/comments/show` - shows a single comment
* `/comments/:comment_id/edit` - allows a single comment to be edited


# API Endpoints
### users
* `GET /api/users` - user info
* `POST /api/users` - sign up

### sessions
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### tracks
* `POST /api/tracks` - create a track
* `GET /api/tracks` - get all tracks
* `GET /api/track/:track_id` - get a specific track
* `PATCH /api/track/:track_id` - updates a track

### annotations
* `GET /api/annotations/:id` - returns a specific annotation
* `POST /api/tracks/:track_id/annotations` - adds an annotation to a track
* `PATCH /api/annotations/:id` - updates an annotation
* `DELETE /api/annotations/:id` - deletes an annotation

### track_comments
* `POST /api/tracks/:track_id/comments` - adds comment to a track
* `PATCH /api/comments/:id` - updates a comment
* `DELETE /api/comments/:id` - deletes a comment

### annotation_comments
* `POST /api/annotation/:annotation_id/comments` - adds comment to an annotation
* `PATCH /api/comments/:id` - updates a comment
* `DELETE /api/comments/:id` - deletes a comment

### annotation_upvotes
* `POST /api/annotation/:annotation_id/upvotes` - adds an upvote to a comment or annotation
* `DELETE /api/upvotes/:id` - removes an upvote

### comment_upvotes
* `POST /api/comments/:comment_id/upvotes` - adds an upvote to a comment or annotation
* `DELETE /api/upvotes/:id` - removes an upvote

# HTML
* `GET /StaticPagesController#root`
