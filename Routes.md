Link to a page that lists your Rails API endpoints and frontend React Router routes. Break these up between HTML and JSON endpoints. Discuss what params, if any, will be needed for each route, and what information will be returned.

# API Endpoints

## `users`

+ `GET /api/users` - returns JSON of user information 
+ `POST /api/users` - takes JSON user object and either creates new user or returns errors with a 400 level status code

## `session`
* `POST /api/session` - takes JSON user information {email, password} and logs in the user 
* `DELETE /api/session` - log out the current user  

## `events` 
* `GET /api/events` - returns array of first 20 event objects from database. 
* `GET /api/events?category=""` returns array of first 20 event objects with the category specified
* `GET /api/events/:id` - show page for event with specified id 
* `POST /api/events` - takes event object as data (event: {}) and creates a new event in the database or returns errors. 
* `PATCH /api/events/:id` - edit event at specificied id by passing in the updated event object
* `DELETE /api/events/:id` - remove event at specified id 

`bookmarks`
* `POST /api/bookmarks` - bookmark an event 
* `DELETE /api/bookmarks` - unbookmark an event 

`registrations`
* `POST /api/registrations` - register for an event 
* `DELETE /api/bookmarks` - unregister for an event 

# Frontend Routes
* `/#/` - splash page (root)
* `/#/events` - events index 
* `/#/events/new` - new event form 
* `/#/events/id` - event show 
* `/#/login` - new session 
* `/#/signup` - new user 
* `/#/users/id` - user show 