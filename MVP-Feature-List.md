# Remember-The-Grail
A remember the milk clone, is a website for users to build a to-do list of tasks, complete them, level up, and experience monty python humor throughout their experience.

## New Account Creation, Log in, Log out, and guest demo / features availible without loggin in.
* Users can sign up, log in, and log out.
* Guest users can do everything but nothing persists.
* Logged in Users are directed to their main page, with their hero stats, their tasks, and lists.

## Landing Page
* Informational page about our site, what it's for, who might use it
* Can make it feel like a slide-show or scrolling content.
* Bonus: Has a tour option that has a lot of information about why to use this site to help you.

## Main Page
* Main Page has a picture of your hero, with your level, experience to next level, and monty python quote for your level
* Main page has a central area for your lists and tasks within those lists.
** Organized by (created date) by default
* Main page has sidebar for list and task creation options, organization options

## Login Page
* Users can log in to return to their tasks and lists
* Users can log in as a guest to use the site with all the features (nothing is saved past session length).

## Tasks and Lists
* A task is a single item. It 2 states of not finished, finished.
* A List is a group of tasks. 2 states finished, unfinished. It is finished when all tasks inside it are finished.
** A List when created and initially empty isn't considered finished.

## Tasks
* Task Name string(50)
* Task Description string(100)
* Task Note
** Task Note is a text field with larger input space for extra details.
* Task Created on
* Task Finished on
* Task Exp given upon completion
* Bonus: Task User defined due-date.
** Bonus: would need added states of pre-due-date, coming up soon due-date, today is due-date, past-due. 
* Bonus: Users can pick from a template of default tasks.
* Bonus: Users can edit all values for a task to give more exp for personally challenging tasks for them.
** Bonus: Restrictions of exp possibilities based on time to finish, or some other logistics.
* Bonus: Autocomplete SmartAdd of task properties, aka maybe templates.
* Bonus: Add repeating tasks that can be finished every week/month
* Bonus: Remember the milk has sub-tasks. Possibly implement?

## Lists
* A List is a collection / container of Tasks
* List name (50)
* Lists have a top and bottom half
* Tasks in the top are not finished. Empty checkbox. Shows exp potential
* Tasks in the bottom are completed. Exp has been earned. Maybe a graphical way to represent that.
** Finished tasks are less eye catching, maybe more greyed out, maybe struck-through, or rgba (x, x, x, 0.7) slightly opaque.
* Lists show a summary of Total exp potential (Bonus: amount currently earned / total amount)
* Lists (if tasks have an estimated time to complete the task) show total time left to complete all tasks in list.
^ Like Aa reading estimates on homework.

## Searching?
* A search allows you to search for a specific task.
* A search searches task Name by default.
* Can optionally check a box to search Task Description and Task Notes as well.

 





