# User-facing routes

## /login
### Log in page
* This page displays a log in form along with buttons to navigate to sign up, or navigate back to landing page.
   * `GET /login`
   * `POST /login`

## /signup
### Sign up page
* This page displays a signup form along with buttons to navigate to log in, or navigate back to landing page.
   * `GET /signup`
   * `POST /signup`

## /
### Home page / landing page
* This page displays the landing page for users who aren't currently signed in. It has a button to sign up and another button to log in. There is also a slideshow to show some of the features / reasons for using the site.
   * `GET /`

## /lists
### Logged in user home page / all tasks
* This page displays what is basically the home page for a user that is currently signed in. On the left there are lists of lists the user has created along with a + button to add more lists or edit list names. In the center of the screen there is a fully visual list with all its tasks listed inside of it. By default the list showing is 'all tasks' list which shows every task associated with the current user. Inside of the 'all tasks' list you can create new tasks, edit tasks and delete tasks.
   * `GET /lists`
   * In the sidebar for creating / editing lists:
      * `POST /lists`
      * `PUT /lists/:listId`
   * Also has the form for creating a new task to the 'all tasks' list:
      * `POST /lists/:listId/tasks`
      * `PUT /lists/:listID/tasks/taskId`

## /lists/:listId
### List page for associated listId
* This page displays the list associated with the listId. On the left there are lists of lists the user has created along with a + button to add more lists. In the center of the screen there is a fully visual list with all its tasks listed inside of it. Inside of the current list you can create new tasks, edit tasks and delete tasks.
   * `GET /lists/:listId`
   * In the sidebar for creating / editing lists:
      * `POST /lists`
      * `PUT /lists/:listId`
   * Also has the form for creating a new task and adding it to the current list or editing a task:
      * `POST /lists/:listId/tasks`
      * `PUT /lists/:listID/tasks/taskId`