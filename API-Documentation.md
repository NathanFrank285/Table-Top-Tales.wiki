# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Comments
* A logged in user may post or delete one of their own comments, removing or adding it to or from the list of visible comments without causing a refresh/redirect.
  * `POST /api/comments`
  * `DELETE /api/comments`

## Likes
* A logged in user can like or unlike a story or comment with visible confirmation without causing a refresh/redirect.
  * `POST /api/likes`
  * `DELETE /api/likes`