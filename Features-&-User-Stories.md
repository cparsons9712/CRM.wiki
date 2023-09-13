# Users/ Roles [Phase 1]
* Users could have one of two roles: Freelancer and Client
* Freelancer should have full access to CRUD any item 
* Clients should only be able to make appointments in the freelancer's availability and send messages to the freelancer
* Freelancer should be able to create a new client
* When a freelancer creates a new client the client receives an email with a username and password
* Client should be able to change their username and password and update their name and email
* When a user signs up their information should be available to the freelancer as a client


# Notes [Phase 1]
* When a freelancer opens a client file they should see a section of notes sorted from most recent to oldest 
* A freelancer should be able to make a new note to include information they need to remember about the client
* A freelancer should be able to update and delete the note


# Task [Phase 1]
* A user should be able to keep track of tasks in a convenient way
* A user should be able to set a due date and priority level for a task
* A task's priority should increase if the due date passes or if been a specific amount of time since the task was created 
* A user should be able to mark a task complete
* A user should be able to link a task to a specific client
* The user should see all tasks related to a client in that client's file


# Bookings [Phase 2]
* A user should see a list of all appointments for the week in the calendar section
* A user should be able to schedule new things, edit old appointments and delete appointments.
* A client should be able to book appointments with the freelancer within the freelancer's availability
* Bookings should be linked to the user's Google account
* The booking calendar and the client's calendars should sync up 
* New clients can schedule only an introductory consultation without being signed in
* Existing clients should not be able to schedule appointments without being signed in
* Bookings should be sorted by time period closest to the current time and later


# Availability [Phase 2]
* Freelancers should be able to set the timeframe of availability in their profile
* Freelancers should be able to schedule bookings outside of availability time frames
* Clients should only be able to schedule appointments within the freelancer's availability
* Freelancers should be able to update availability but not delete or make them.


# Messages [Phase 3]
* Users who are not logged in can send a message to the freelancer
* Users should not be able to send a logged message with an email address that exists in the database
* Users that exist must be logged in to send a message
* Messages should be linked to specific clients or tagged as a new client
* Freelancers should be able to send messages to users
* When reading messages a freelancer should be able to quickly and easily book appointments, create tasks, or email the client back
* Freelancer should see messages from most recently sent to oldest
* Freelancer should be able to tag the message as addressed to hide from the main view


# Settings [Phase 3]
* In the profile the user should be able to set certain preferences 
* The user should be able to choose what theme they want their css set to
* The user should be able to set a time frame for a task to increase the priority level if it has not been completed
* The user should be able to set whether or not a priority level increases if the task is past due
* The user should be able to set whether a priority increases up one level or skips to high if the task is past the due date
