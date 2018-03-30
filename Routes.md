# Frontend Routes
* /login 
* /signup
* /users/:userId - user profile
* /annotations/new - create an annotation
* /annotations/show
* /annotations/annotationId/edit
* /comments/new - create a new comment
* /comments/show
* /comments/:commentId/edit



# API Endpoints
### users
* GET /api/users - user info
* POST /api/users - sign up

### annotations
* GET /api/annotations
* GET /api/annotations/:id
* POST /api/annotations
* PATCH /api/annotations/:id
* DELETE /api/annotations/:id

### comments
* GET /api/comments
* GET /api/comments/:id
* POST /api/comments
* PATCH /api/comments/:id
* DELETE /api/comments/:id

### likes
* POST /api/likes
* DELETE /api/likes