Link to a page that lists your Rails API endpoints and frontend React Router routes. Break these up between HTML and JSON endpoints. Discuss what params, if any, will be needed for each route, and what information will be returned.

API ENDPOINTS

users

* GET /api/users - returns user information
* POST /api/users - sign up 

session
* POST /api/session - log in 
* DELETE /api/session - log out

events 
* GET /api/events - returns relevant events filtered by data/params
* GET /api/events/id - show page for event with id 
* POST /api/events - create new event (associated with current user)
* PATCH /api/events/id - edit event (must be logged in and event creator)
* DELETE /api/events/id - remove event (must be logged in and event creator)

bookmarks
* POST /api/bookmarks - bookmark an event 
* DELETE /api/bookmarks - unbookmark an event 

registrations 
* POST /api/registrations - register for an event 
* DELETE /api/bookmarks - unregister for an event 
