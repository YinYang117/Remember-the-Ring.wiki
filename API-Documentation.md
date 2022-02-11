# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Lists
* A logged in user may create, edit or delete their own lists without causing a refresh/redirect.
   * `POST /api/lists`
   * `PUT /api/lists/:listId`
   * `DELETE /api/lists/:listId`

## Tasks
* A logged in user may create, edit or delete their own tasks without causing a refresh/redirect.
   * `POST /api//lists/:listId/tasks/:taskId`
   * `PUT /api/lists/:listId/tasks/:taskId`
   * `DELETE /api/lists/:listId/tasks/:taskId`