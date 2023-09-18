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

### Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials - username or password is incorrect"
    }
    ```

### Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request"
      "errors": {
        "credential": "Email or username is required",
        "password": "Password is required"
      }
    }
    ```

### Resource not found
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
      "auth": 0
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
  * GET /notes/${client_id}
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
               "Client": {
                   "firstName": "Joe",
                   "lastName": "Schmo",
                   "email": "schmo@gmail.com",
                   "phoneNumber": "7069991111"
                 }
                "priority": "High",
                "completed": "False",
                "description": "Be kind",
                "due_date": "2023-11-19",
                "created_at" : "2023-11-19":
              }
             ]
            }
     ```
### Get Client Task
Returns all task associated with a specific client
* User must be logged in
* Request
  * GET  '/task/${client_id}'
* Response 
  * Status Code: 200
  * Headers:
      * Content-Type: application/json
  * Body:
     ```json
      { "Task" : [
          { 
            "priority": "High",
            "completed": "False",
            "description": "Be Kind"
            "due_date" : "2023-11-19"
            "created_at": "2023-11-19"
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
    "client_id": 3,
    "description": "parkour",
    "priority": "High",
    "due_date": "2023-11-19"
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
    "client_id": 3,
    "description": "parkour",
    "priority": "High",
    "due_date": "2023-11-19",
    "completed": "False",
    "created_at": "2023-11-19",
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
    "description": "be dope",
    "priority": "High",
    "due_date": "2023-11-19",
    "completed": "False"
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
     "client_id": 3,
     "description": "Do the thing",
     "priority": "High",
     "due_date": "2021-11-19",
     "completed": "False",
     "created_at": "2021-11-19",
  }
  ```
validations
* "description": "Description should be between 2 and 35 characters”
* "client_id": “Client ID is required”
* "priority" : “Invalid ENUM entry- priority must be either High, Medium, or Low”
* "due_date" : “Due date must be a valid date format YYYY-MM-DD”
* "due_date": “Due date cannot be a date that has past:” 
* "completed": “completed must be a boolean”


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

# Bookings

### Get all Bookings
Returns all scheduled appointments for signed in user

* Request
  * GET /bookings
* Response 
  * A user must be signed in
  * Status Code: 200
  * Headers:
      * Content-Type: application/json
  * Body:
     ```json
        {
           "Bookings":  [
 	      {
               "Client": {
                   "firstName": "Joe",
                   "lastName": "Schmo",
                   "email": "schmo@gmail.com",
                   "phoneNumber": "7069991111"
                 }
                "day": "2023-11-19",
                "time": "12:30:00",
                "notes": "Initial consult",
                "location": "phone",
                "created_at" : "2023-11-19"
              }
             ]
            }
     ```
### Get Appointments by Client/ Freelancer
Will return all bookings that a signed in user has with another specific user
* User must be logged in
* Request
  * GET '/bookings/${user_id}'
* Response 
  * Status Code: 200
  * Headers:
      * Content-Type: application/json
  * Body:
     ```json
      { "Bookings" : 
        [
          {     
                "day": "2023-11-19",
                "time": "12:30:00",
                "notes": "Initial consult",
                "location": "phone",
                "created_at" : "2023-11-19"
           } 
         ]
       }
     ```

### Create a new Appointment
Creates and returns a new booking
* Require Authentication: true
* Request
  * POST "/booking"
  * Headers:
	Content-Type: application/json
Body:
  ```json
  {
    "client_id": 3,
    "day": "2023-11-15",
    "time": "14:00:00",
    "notes": "Handle taxes"
    "location": "12 main street"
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
    "Client":{
       "id": 3
       "firstName": "Rebecca",
       "lastName": "White"
     },
    "day": "2023-11-15",
    "time": "14:00:00",
    "notes": "Handle taxes"
    "location": "12 main street"
    "created_at": "2023-11-19",
  }
  ```
validations
 * "notes": "notes should be between 2 and 35 characters”
* “client_id”: “Client ID is required”
* “day” : “Day must be a valid date in the future”
* “time” : “time must be a valid time”
* “location”: “Location is required” 


### Edit Appointment
Updates and returns an existing booking.

* Require Authentication: true
* Request
  * PUT “/booking/${id}”
  * Headers:
	Content-Type: application/json
Body:
  ```json
  {
    "day": "2023-11-15",
    "time": "14:00:00",
    "notes": "Handle taxes"
    "location": "12 main street"
  }

  ```
Successful Response
* Status Code: 201
* Headers:
* Content-Type: application/json
* Body:
  ```json
  {
    "id": 6
    "Client:{
       "id": 3,
       "firstName": "Rebecca",
       "lastName": "Wilson"
    },
    "day": "2023-11-15",
    "time": "14:00:00",
    "notes": "Handle taxes"
    "location": "12 main street"
    "created_at": "2021-11-19",
  }
  ```
validations
* "notes": "Notes should be between 2 and 35 characters”
* "day" : "Day should be a valid date in the future"
* "time" : “Time should be a valid time”
* "location": “Location is required” 


### Delete an appointment

Deletes an existing booking.

* User must be logged in
* Booking must belong to the current user

* Request
  * Method: DELETE
  * URL: /booking/${id}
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
# Avaliability 

### Edit Availability 
A freelancer can change the hours that a client is able to book an appointment for them

* Require Authentication: true
* Request
  * PUT “/availability/${id}”
  * Headers:
	Content-Type: application/json
Body:
  ```json
  {
    "startTime": "08:00:00",
    "endTime": "16:00:00",
  }

  ```
Successful Response
* Status Code: 201
* Headers:
* Content-Type: application/json
* Body:
  ```json
  {
    "id" : 1
    "user_id": 3,
    "day": "Monday",
    "startTime": "08:00:00",
    "endTime": "16:00:00"
  }
  ```
validations
* "startTime": "startTime should be a valid time input”
* "endTime" : "endTime should be a valid time input"

# Messages

### Get all Messages
Returns all messages a signed in user has sent or recieved

* Request
  * GET /messages
* Response 
  * A user must be signed in
  * Status Code: 200
  * Headers:
      * Content-Type: application/json
  * Body:
     ```json
        {
           "Messages":  [
 	      {
               "From": {
                   "id": 2
                   "firstName": "Joe",
                   "lastName": "Schmo",
                   "email": "schmo@gmail.com",
                   "phoneNumber": "7069991111"
                 },
               "To": {
                   "id": 2
                   "firstName": "Joe",
                   "lastName": "Schmo",
                   "email": "schmo@gmail.com",
                   "phoneNumber": "7069991111"
                }
                "message": "Hello, I hope you are well today!",
                "addressed": False,
                "created_at" : "2023-11-19 12:30:00"
              }
             ]
            }
     ```

### Send a Message
Creates and returns a new Message
* Require Authentication: true
* Request
  * POST "/messages"
  * Headers:
	Content-Type: application/json
Body:
  ```json
  {
     "to_id":  2,
     "message":  "Hello, I hope you are well",
  }
  ```
Successful Response
* Status Code: 201
* Headers:
* Content-Type: application/json
* Body:
  ```json
 	      {
               "To": {
                   "id": 2
                   "firstName": "Joe",
                   "lastName": "Schmo",
                   "email": "schmo@gmail.com",
                   "phoneNumber": "7069991111"
                 }
                "message": "Hello, I hope you are well today!",
                "addressed": False,
                "created_at" : "2023-11-19 12:30:00"
              }
  ```
validations
 * "notes": "notes should be between 2 and 35 characters”
* “client_id”: “Client ID is required”
* “day” : “Day must be a valid date in the future”
* “time” : “time must be a valid time”
* “location”: “Location is required” 

### Edit Message
Marks a message as addressed

* Require Authentication: true
* Request
  * PUT “/messages/${id}”
  * Headers:
	Content-Type: application/json
Body:
  ```json
  {
    "addressed": True
  }

  ```
Successful Response
* Status Code: 201
* Headers:
* Content-Type: application/json
* Body:
  ```json
 	      {
               "From": {
                   "id": 2
                   "firstName": "Joe",
                   "lastName": "Schmo",
                   "email": "schmo@gmail.com",
                   "phoneNumber": "7069991111"
                 },
                "message": "Hello, I hope you are well today!",
                "addressed": True,
                "created_at" : "2023-11-19 12:30:00"
              }
  ```

# Services

### Get Services by Freelancer
Will return all services a freelancer offers
* Request
  * GET '/services/${freelancer_id}'
* Response 
  * Status Code: 200
  * Headers:
      * Content-Type: application/json
  * Body:
     ```json
      { "Services" : 
        [
          {     
                "id": 1,
                "name": "Pressure Washing",
                "description": "I can pressure wash houses, sidewalks, windows, cars. Anything you need to be cleaned by high power water"
           } 
         ]
       }
     ```

### Create a new Service
Creates and returns a new booking
* Require Authentication: true
* Request
  * POST "/services"
  * Headers:
	Content-Type: application/json
Body:
  ```json
  {
     "name": "Pressure Washing",
     "description": "I can pressure wash houses, sidewalks, windows, cars. Anything you need to be cleaned by high power water"         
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
    "freelancer_id": 4,
    "name": "Pressure Washing",
    "description": "I can pressure wash houses, sidewalks, windows, cars. Anything you need to be cleaned by high power water"       
  }
  ```
validations
* “freelancer_id”: “User Must be a freelancer with an auth code of 1”
* “name”: “Name must be a valid string with a length between 2 and 50 characters”
* “description”: “Description can be no more than 250 characters”



### Edit Service
Updates and returns an existing booking.

* Require Authentication: true
* Request
  * PUT “/service/${id}”
  * Headers:
	Content-Type: application/json
Body:
  ```json
  {
    "name": "Pressure washing",
    "description": "I can pressure wash houses, sidewalks, windows. Anything that can handle high-power water. NO cars.",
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
    "freelancer-id": 4,
    "name": "Pressure washing",
    "description": "I can pressure wash houses, sidewalks, windows. Anything that can handle high-power water. NO cars."
  }
  ```
validations
* “name”: “Name must be a valid string with a length between 2 and 50 characters”
* “description”: “Description can be no more than 250 characters”



### Delete a Service

Deletes an existing Service.

* User must be logged in
* Service must belong to the current user

* Request
  * Method: DELETE
  * URL: /service/${id}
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
# Reviews
### Get Reviews by Freelancer Id
Will return all reviews left for a freelancer
* Request
  * GET '/reviews/${freelancer_id}'
* Response 
  * Status Code: 200
  * Headers:
      * Content-Type: application/json
  * Body:
     ```json
      { "Reviews" : 
        [
          {     
                "id": 1,
                "Client": {
                    "id": 2
                    "firstName": "Rebecca",
                    "lastName": "White",
                 }
                "stars": 5,
                "text": "Did a fantastic job on my stuff",
                "createdAt": "2023-10-13 10:35:00"
           } 
         ]
       }
     ```

### Leave a Review
Creates a new review for a freelancer
* Require Authentication: true
* Request
  * POST "/review/new/${freelancer_id}"
  * Headers:
	Content-Type: application/json
Body:
  ```json
  {
     "stars": "5",
     "text": "Did a fantastic job doing stuff for me."         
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
    "freelancer_id": 4,
    "Client":{
       "id" : 3
       "firstName": "Rebecca"
       "lastName": "White"
     }
    "stars": 5,
    "text": "Did a fantastic job on my stuff"       
  }
  ```
validations
* There must be a valid client-freelancer relationship
* User can only leave one review per freelancer
* “stars”: “Stars must be an integer between 0 - 5”
* “text”: “Text must be a string with a length between 2 and 255 characters”

### Edit Review
Updates and returns an existing review.

* Require Authentication: true
* Request
  * PUT “/review/${id}”
  * Headers:
	Content-Type: application/json
Body:
  ```json
  {
    "stars": 5,
    "text": "Did a fantastic job on my stuff.",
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
    "freelancer_id": 4,
    "Client": {
        "id": 2,
        "firstName": "Rebecca",
        "lastName": "White", 
     }
    "stars": 5,
    "text": "Did a great job on my stuff"
  }
  ```
validations
* “stars”: “Stars must be an number between 0 and 5”
* “text”: “Text must be between 2 and 250 characters”


### Delete a Review

Deletes an existing Review.

* User must be logged in
* Review must belong to the current user

* Request
  * Method: DELETE
  * URL: '/review/${id}'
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
# Relationships

### Get Relationships
Returns all users with whom the current user has a relationship with
* Request
  * GET '/relationships'
* Response 
  * Status Code: 200
  * Headers:
      * Content-Type: application/json
  * Body:
     ```json
      { "Clients" : 
        [
          { 
            "id": 2
            "firstName": "Rebecca",
            "lastName": "White",
            "email": "RWhite@gmail.com"
            "phoneNumber": "7065555555"
           } 
         ]
         "Freelancers": 
           [
             { 
             "id": 2
             "firstName": "Rebecca",
             "lastName": "White",
             "email": "RWhite@gmail.com"
             "phoneNumber": "7065555555"
             "tile": "Web Developer"
            } 
          ]
       }
     ```
### Get all Freelancers
Returns all freelancers
* Request
  * GET '/relationships/all'
* Response 
  * Status Code: 200
  * Headers:
      * Content-Type: application/json
  * Body:
     ```json
      { 
         "Freelancers": 
           [
             { 
             "id": 2
             "firstName": "Rebecca",
             "lastName": "White",
             "email": "RWhite@gmail.com",
             "phoneNumber": "7065555555",
             "tile": "Web Developer",
             "aboutMe": "Cool, calm and collected. Call me spiderman cus I am making webs"
             "avgRating": 4.5
            } 
          ]
       }
     ```


### Create new Relationship 
Creates a relationship between a client and freelancer
* Require Authentication: true
* Request
  * POST "/relationships"
  * Headers:
	Content-Type: application/json
Body:
  ```json
  {
     "client_id": 3,
     "freelancer_id: 1        
  }
  ```
Successful Response
* Status Code: 201
* Headers:
* Content-Type: application/json
* Body:
  ```json
  {    
    Client: {
      "id": 3,
      "firstName": "Rebecca",
      "lastName": "White",
      "email": "rWhite@gmail.com",
      "phoneNumber": "7065555555"
    }   
    Freelancer: {
      "id": 3,
      "firstName": "Rebecca",
      "lastName": "White",
      "email": "rWhite@gmail.com",
      "phoneNumber": "7065555555"
      "title": "Web Developer",
      "aboutMe": "Calm, cool, collected"
    }  
  }
  ```
