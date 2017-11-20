Link to a document outlining the database schema for your app. Build up the schema by walking through your app's wireframes. Think carefully about what data will be needed for each view and the best way to store that data. Make note of any database-level validations and foreign key relationships.

# Users

| column name | data type | details               |
| ------------| --------- | ----------------------|
| id          | integer   |not null, primary key  |
| username | string | not null, indexed |
| email | string | not null, indexed |
| session_token | string | not null, indexed |
| password_digest | string | not null, indexed |


* user has_many saved_events through bookmarks 
* user has_many created_events through creator_id foreign key on events
* user has_many registered_events through registrations
* email IS required to make account. 

# Events 

| column name | data type | details               |
| ------------| --------- | ----------------------|
| id | integer | not null, primary key |
| title | string | not null |
| image_url | string | not null, default: some kind of stock picture |
| category | string | not null, default: uncategorized |
| location | string | not null, default: san francisco |
| datetime | datetime | optional |
| body | text | optional |
| creator_id | integer | not null, index, foreign key|

* creator_id is a more semantic reference to user_id
* event belongs_to creator (user)
* event has_many attendees through registrations
* (MAYBE?) event has_many potential_attendees through bookmarks 

# Bookmarks 

| column name | data type | details               |
| ------------| --------- | ----------------------|
| id | integer | not null, primary key |
| user_id | integer | not null, indexed, foreign key | 
| event_id | integer | not null, indexed, foreign key |

* Joins the user to the event under the bookmarks association 
* If a user has already registered for the event, they should not be allowed to bookmark the event as well. 

# Registrations

| column name | data type | details               |
| ------------| --------- | ----------------------|
| id | integer | not null, primary key |
| user_id | integer | not null, indexed, foreign key |
| event_id | integer | not null, indexed, foreign key |

* Joins the user to the event under the registrations association. 
* If a user has already bookmarked the event then it will use a transaction to remove the bookmark entry and add the registration. 

ALL TABLES HAVE TIMESTAMPS