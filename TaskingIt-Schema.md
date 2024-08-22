<img width="788" alt="Screenshot 2024-08-22 at 12 15 07 PM" src="https://github.com/user-attachments/assets/fd0d80c4-b84b-44ea-936e-adb1a4a32aa6">

Backend Routes

## Users

`GET /api/users/`
* Returns the information for all users

`GET /api/users/:id`
* Returns the information for one user
Sessions

`GET /api/auth/`
* Returns the information for the logged in user

`POST /api/auth/signup`
* Signs a new user up

`POST /api/auth/login`
* Logs in a user

`DELETE /api/auth/`
* Logs out a user

## Projects

`GET /api/projects/:userId`
* Returns all projects by the user

`POST /api/projects/`
* Creates a new project

`GET /api/projects/:projectId`
* Returns the information for one project including the tasks

`DELETE /api/projects/:projectId`
* Deletes a project

## Tasks

`GET /api/projects/:projectId/tasks`
* Returns the information for all tasks within a project

`POST /api/projects/:projectId/tasks`
* Creates a new task

`PUT /api/taks/:taskId`
* Edits the information for one task

`DELETE /api/task/:taskId`
* Deletes a task
