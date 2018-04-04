# Functional Component Hierarchy
* `Root`
    * `App`
        * `NavBar`
        * `MainPage` (all other components are rendered inside here)
        * `Footer`

# NavBar
* NavBar
    * Components:
        * `SessionContainer` / `Session`
            * State: `session`

# Session
* `SessionFormContainer` + `SessionForm`
    * Route: `/#/login` + `/#/signup`
    * State: `errors.login`


# User Profile Page
* Route: `/#/users/:userId`
* State: `users`
* `ProfileIndexContainer`
    * `ProfileIndex`
        * `ProfileIndexItem`

# Tracks
* Route: `/#/tracks/:trackId`
* State: `tracks`
* `TrackIndexContainer`
    * `SongInfo`
    * `Lyrics`
    * `Annotations`
    * `TrackComments`
    * `AnnotationComments`

# Annotation Form 
* Route: `/#/tracks/:trackId/annotations/:annotationId`
* State: `annotations`
* `AnnotationFormContainer` 
    * `AnnotationForm`

# Comment Form
* Routes:
    *`/#/tracks/:trackId/comments/:commentId`
    *`/#/annotations/:annotationId/comments/:commentId`
* `CommentFormContainer`
    * `CommentForm`
