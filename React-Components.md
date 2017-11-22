In conjunction with the wireframes, diagram a tree indicating your application's overall component structure.

Discuss how you will nest your components. If components will need containers, indicate what state and dispatch props they will need. For presentational components, discuss what props and state they will need.

Map out your React Routes with their respective components and paths.

See the sample for an example of this.

* Root 
  * App
    * Navbar 
    * MainPage 
    * Footer

* NavBar
  * Components:
    * Brand 
    * SessionButtonsContainer and SessionButtons 
      * State: session

Events 

* EventIndexContainer + EventIndex
  * Route: `/#/events/`
  * State: events
  * Components:
    * EventIndexItem 
      * State: events[:id], ui
    * SideBar
        * FilterItem 


* EventShowContainer + EventShow
  * Route: `/#/events/:eventId`
  * State: events, ui

Session 

* SessionFormContainer + SessionForm 
  * Route: `/#/login` and `/#signup`
  * State: errors.login 

