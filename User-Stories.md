# User stories:

## Users

### Sign Up

As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
* When I'm on the /signup page:
  * I would like to be able to enter my first name, last name, email, and preferred password on a clearly laid out form.
  * I would like the website to log me in upon successful completion of the sign-up form.
    * So that I can seamlessly access the site's functionality

When I enter invalid data on the sign-up form: 
* I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
  * So that I can try again without needing to refill forms I entered valid data into.

As a registered User who clicks on sign up by accident
* I want a button that will redirect me to the Login page
  * So I seamlessly access the login page.

### Log in

As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
* When I'm on the /login page:
  * I would like to be able to enter my email and password on a clearly laid out form.  
  * I would like the website to log me in upon successful completion of the lob-up form.
    * So that I can seamlessly access the site's functionality

When I enter invalid data on the log-up form:
* I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
  * So that I can try again without needing to refill forms I entered valid data into.

As a unregistered User who clicks on Login by accident
* I want a button that will redirect me to the Sign up page
  * So I seamlessly access the Sign up page.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the /signup or /login pages:
  * I can click on a Demo User button to log me in and allow me access as a normal user.
    * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
  * I can log out of my account and be redirected to a page displaying the Login screen || Home page.
    * So that I can easily log out to keep my information secure.

## Task:

### Create

As a logged in and registered User I want to be able to create a new task
* When I click a button on the left titled "new task" it will prompt me with a form
  * I can fill out the form to create a new task
  * The new task will be created within the list that I'm currently in
    * Or will default to the hidden uncategorized tasks list
      * So that I can remember my tasks and have them organized after creation.

### View
As a logged in and registered User I want to be able to view all the tasks that I've created
* When I've loggin in, I'd like to all tasks by default
* When I've selected a list, I want to see only tasks within that list.
  * So that I'm able to see my tasks and filter my view based on my current list selection.

### Edit:
As a logged in and registered User I want to be able to edit my tasks.
* When I’ve selected a task, an edit (and delete) button will appear to the right of the task.
* I can click on an edit button and an edit form (same as new task creation) appears pre-populated with the values already in that task.
  * I can confirm my changes to patch the task with a confirm button.
  * I can cancel my changes with a cancel button with removes the edit form for that task and leaves the task unaltered.
    * So that I can change my task details .

### Delete:
As a logged in and registered User I want to be able to delete my tasks
* When I’ve clicked on a task a delete (and edit) button will appear to the right of the task.
* If I click on multiple tasks, a delete all button appears above the tasks to the right
  * So I can delete one or many tasks that I dont want.

### Complete:
As a logged in and registered User I want to be able to complete my tasks.
* When I click on the "complete this task" checkbox for a task it will disappear from the upper 'to-do' list area.
  * And reappear at the top of my completed tasks in the lower list area.
  * And will also be struck through, partially opaque, and / or greyed out.
    * So that I can complete my tasks that I've set and feel rewarded.

### Undo:
As a logged in and registered User I want to be able to complete my tasks
* When I click on the "complete this task" checkbox for a task it will disappear from the upper 'to-do' list area.
  * It will also add the completed task into a stack of tasks completed
    * So that I can undo my action if I accidentally click on a checkbox.

### Gain Experience:
As a logged in and registered User I want to be able to complete my tasks
* I click on the "complete this task" checkbox for a task. 
  * This action will also add the experience value for that task to the Hero's total experience gain
    * Which may trigger the Hero to level up.
  
## Lists:

### List Creation:
As a logged in and registered User I want to be able to create a new list
* When I click on a button labeled New List at the top of the list area
  * A form appears that allows me to enter a list title and pick a list category
* When I click on the confirm button this 


### List View:
As a logged in and registered User I want to be able to view my lists
* When I log in, I want a list containing all tasks to be presented to me be default
* When I click on a list on the side bar, I want all the tasks in that list to be presented to me
  * If a list is empty no tasks should be present
  * The list that I'm currently viewing should be indicated on the sidebar with a highlight
    * So that I can quickly see certain categories of my Tasks

### List Edit:
As a logged in and registered User I want to be able to edit my lists
* When I click on a list, a button for editing and deleting will appear next to the list
* When I click on the list edit button I should be prompted with a form that has that list name and current category pre-populated in it
* After changing the list name, or not, I can click a confirm button on the form to save my changes
  * So that I can edit the names of my list for further organization

### List Deletion:
As a logged in and registered User I want to be able to delete a list
* When I click on a list, a button for editing and deleting will appear next to the list name
* When I click on the delete button, a confirmation prompt will appear with two buttons.
* When I click the positive confimation, the list will be deleted, along with all tasks in that list
  * So that I can get rid of lists and their tasks that are no longer needed.

### List Categories:
As a logged in and registered User I want to be able to see my lists organized by category
* Each list should belong to a category, or the unorganized category
  * So that I can group similar lists together 

## Search:

### Search view:
As a logged in and registered User I want to be able to view the results of a search
* After entering my search parameters, all the tasks in my task area will only include tasks that match my query
  * So that I can find specific tasks easily

### Search edit:
As a logged in and registered User I want to be able to edit my searching parameters
* After interacting with the search bar, additional search options will be displayed:
  * These options include the searching of Task descriptions during the query
  * These search options also include the experience amount that a task is worth
    * So that I can further refine my searches for very specific tasks

### Search Delete:
As a logged in and registered User I want to be able to delete my searching parameters
* By clicking a small x button in the far right of the search bar to clear any parameters I've entered.
  * So that I can return to the default way of viewing tasks.







    
    



