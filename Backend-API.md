## Error Responses: 

### Log in Required

* Status code: 401
* Headers
    * Content-Type: application/json
* Body:
    ```json
    { 
       "message": "Authentication required- you must be logged in to view this"
    }
    ```

### Does not have authorization

* Status code: 403
* Headers
    * Content-Type: application/json
* Body:
    ```json
    { 
       "message": "Forbidden- You do not have permission to view this resource"
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials - username or password is incorrect"
    }
    ```

* Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request" or "Validation error"
      "errors": {
        "credential": "Email or username is required",
        "password": "Password is required"
      }
    }
    ```

* Resource not found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Search Failed - Requested Resource ${resourceType} was not found"
    }
    ```

## Users: 

### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: `GET`
  * URL: `/session`
  * Body: none

* Successful Response when there is a logged-in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
        "aboutMe": "I am a person who does things! isn't that neat!"
        "phoneNumber": "(706) 972-6754",
        "auth": 1
      }
    }
    ```

* Successful Response when there is no logged-in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": null
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: `POST`
  * URL: `/session`
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "credential": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
        "phoneNumber": "(706) 972-6754",
        "aboutMe": "I am a person who does things! isn't that neat!"
        "auth": 1
      }
    }
    ```
* Validations
   * username is required
   * password is required


### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: `POST`
  * URL: `/users`
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "phoneNumber": "(706) 972-6754",
      "username": "JohnSmith",
      "password": "secret password"
      " 
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "phoneNumber": "(706) 972-6754",
        "username": "JohnSmith"
        "aboutMe": ""
        "auth": 0
      }
   }
    ```

* Validations
  * "email": "User with that email already exists"
  * "username": "User with that username already exists"
  * "email": "Invalid email",
  * "username": "Username is required",
  * "firstName": "First Name is required",
  * "lastName": "Last Name is required",
  * "phoneNumber": "Invalid phone number"

# Notes

### Get all notes for the client
Returns all notes created for a specific client
* Require Authentication: True
* Request
  * GET /notes/${id}
* Response 
  * Status Code: 200
  * Headers:
      * Content-Type: application/json
  * Body:
     ```json
        {
           "Notes": [
             {
               "id": 1,
               "user_id": 1,
               "client_id": 3,
               "text": "Really likes sandwiches... too much so" ,
               "createdAt": "2021-11-19 20:39:36",
               "updatedAt": "2021-11-19 20:39:36"
                }
             }
             ]
         }
     ```

### Create a new Note
Create a Note
Creates and returns a new note.
* Require Authentication: true
* Request
  * POST “/spots/${id}”
  * Headers:
	Content-Type: application/json
Body:
  ```json
  {
     "text": "Don’t mention turtles",
  }
  ```
Successful Response
* Status Code: 201
* Headers:
* Content-Type: application/json
* Body:
  ```json
  {
     "id": 1,
     "client_id": 1,
     "text": "Don’t mention turtles",
     "createdAt": "2021-11-19 20:39:36",
     "updatedAt": "2021-11-19 20:39:36"
  }
  ```
validations
 * "clientId": "Client ID is required
 * "text": "Text must be between 3 and 50 characters long" 

### Edit Note
Updates and returns an existing note.

* Require Authentication: true
* Request
  * POST “/notes/${id}”
  * Headers:
	Content-Type: application/json
Body:
  ```json
  {
     "text": "Don’t mention turtles",
  }
  ```
Successful Response
* Status Code: 201
* Headers:
* Content-Type: application/json
* Body:
  ```json
  {
     "id": 1,
     "client_id": 3
     "text": "Don’t mention turtles",
     "createdAt": "2021-11-19 20:39:36",
     "updatedAt": "2021-11-19 20:39:36"
  }
  ```
validations
 * "text": "Text must be between 3 and 50 characters long" 

### Delete a Note

Deletes an existing note.

* User must be logged in
* Note must belong to the current user

* Request
  * Method: DELETE
  * URL: /notes/:id
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```
# Task

### Get all task
Returns all task 
* Client must be logged in
* Request
  * GET /task
* Response 
  * Status Code: 200
  * Headers:
      * Content-Type: application/json
  * Body:
     ```json
        {
           "Task":  [
 	  {
                    “Client” :{
                          “firstName” : “Joe”,
                           “lastName”: “Schmo”,
                            “email”: “schmo@gmail.com” ,
                             “phoneNumber”:  “(706) 444-4444”
	         }
                    “priority” :  “High”,
                     “completed”: False,
	       “description” : “Do the form for the thing”,
                      “due_date”: "2021-11-19",
	        “created_at”: "2021-11-19",
                       “completed_at”: “"2021-11-19"
	  }
	]
         }
     ```
### Get Client Task
Returns all task associated with a specific client
* User must be logged in
* Request
  * GET ’ /task/${client_id}’
* Response 
  * Status Code: 200
  * Headers:
      * Content-Type: application/json
  * Body:
     ```json
        {
           "Task":  [
 	  {
                    “priority” :  “High”,
                     “completed”: False,
	       “description” : “Do the form for the thing”,
                      “due_date”: "2021-11-19",
	        “created_at”: "2021-11-19",
                       “completed_at”: "2021-11-19"
	  }
	]
         }
     ```

### Create a new Task
Creates and returns a new task
* Require Authentication: true
* Request
  * POST “/task”
  * Headers:
	Content-Type: application/json
Body:
  ```json
  {
    “client_id”: 3
     "description": "Do the thing",
     “priority” : “High”
      “due_date” "2021-11-19"
  }
  ```
Successful Response
* Status Code: 201
* Headers:
* Content-Type: application/json
* Body:
  ```json
  {
     "id": 1
     “client_id”: 3
     "description": "Do the thing",
     “priority” : “High”
      “due_date”: "2021-11-19"
       “completed”: False
        “created_at”: "2021-11-19"
        “completed_at”: null
  }
  ```
validations
 * "description": "Description should be between 2 and 35 characters”
* “client_id”: “Client ID is required”
* “priority” : “Invalid ENUM entry- priority must be either High, Medium, or Low”
* “due_date” : “Due date must be a valid date format YYYY-MM-DD”
* “due_date”: “Due date cannot be a date that has past:” 


### Edit Task
Updates and returns an existing task.

* Require Authentication: true
* Request
  * POST “/tasks/${id}”
  * Headers:
	Content-Type: application/json
Body:
  ```json
  {
    “client_id”: 3
     "description": "Do the thing",
     “priority” : “High”
      “due_date” "2021-11-19"
      “completed” False
  }
  ```
Successful Response
* Status Code: 201
* Headers:
* Content-Type: application/json
* Body:
  ```json
  {
     "id": 1
     “client_id”: 3
     "description": "Do the thing",
     “priority” : “High”
     “due_date”: "2021-11-19"
     “completed”: False
     “created_at”: "2021-11-19"
     “completed_at”: null
  }
  ```
validations
* "description": "Description should be between 2 and 35 characters”
* “client_id”: “Client ID is required”
* “priority” : “Invalid ENUM entry- priority must be either High, Medium, or Low”
* “due_date” : “Due date must be a valid date format YYYY-MM-DD”
* “due_date”: “Due date cannot be a date that has past:” 
* “completed”: “completed must be a boolean”


### Delete a task

Deletes an existing task.

* User must be logged in
* Task must belong to the current user

* Request
  * Method: DELETE
  * URL: /tasks/${id}
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```

