Users

Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    * When I'm on the /signup page:
        * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the sign-up form.
            * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the sign-up form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        * So that I can try again without needing to refill forms I entered valid data into.
Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
    * When I'm on the /login page:
        * I would like to be able to enter my email and password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the lob-up form.
            * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the log-up form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
            * So that I can try again without needing to refill forms I entered valid data into.
Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
    * When I'm on either the /signup or /login pages:
        * I can click on a Demo User button to log me in and allow me access as a normal user.
            * So that I can test the site's features and functionality without needing to stop and enter credentials.
Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
    * While on any page of the site:
        * I can log out of my account and be redirected to a page displaying recent FauxTweets.
            * So that I can easily log out to keep my information secure.
1. FauxTweets

Create Projects

* As a logged in user, I want to be able to post new Projects.
    * When I'm on the /projects page:
        * I can create a new project.
            * So that I can categorize my tasks under their respective Project.
Viewing Projects

* As a logged in user, I want to be able to view my Projects.
    * When I'm on the /projects page:
        * I can view all of my created projects.
            * So that I can view all the different projects I have going on.
* As a logged in user, I want to be able to view a specific Project and its associated Project tasks and subtasks.
    * When I'm on the /projects/:id page:
        * I can view the content of the Project, as well as the associated tasks.
            * So that I can read and interact with the my tasks to see what I have to get done.
Updating Projects

* As a logged in user, I want to be able to edit my Project by clicking an Edit button associated with the Project in the side navigation bar.
    * When I'm on the /project/:id:
        * I can click "Edit" to make permanent changes to Projects I have posted.
            * So that I can fix any errors I make in my Project.
Delete Projects

* As a logged in user, I want to be able to delete my Project  by clicking a Delete button associated with the Project  in the side navigation bar. 
    * When I'm on the /project/:id:
        * I can click "Delete" to permanently delete a Project t I have posted.
            * So that when I realize I don’t want it or need it anymore,  I can easily remove it.
2. Tasks

Create Tasks

* As a logged in user, I want to be able to post new Tasks
    * When I'm on the /project/:id page:
        * I should be able to click on the “Add task” button.
        * I can write and submit a new task
        * So that I can plan my tasks for the day/week/month.
Viewing Tasks

* As a logged in, I want to be able to view a selection of the all my tasks in Projects.
    * When I'm on the /project/:id page:
        * I can view all the tasks for my project.
            * So that I can see all my tasks for this project
Updating Tasks

* As a logged in user, I want to be able to edit my tasks by clicking an Edit button associated with the respective task.
    * When I'm on the /project/:id page: 
        * I can click "Edit" to make permanent changes to comments that I have posted.
            * So that I can fix any errors I make in my tasks. 
Deleting Comments

* As a logged in user, I want to be able to delete my tasks by clicking a Delete button associated with the Projects feature.
    * When I'm on the /project/:id page:
        * I can click "Delete" to permanently delete a task I have posted.
            * So that when I realize I don’t longer need that task I can delete it.
