Link to a document outlining the database schema for your app. Build up the schema by walking through your app's wireframes. Think carefully about what data will be needed for each view and the best way to store that data. Make note of any database-level validations and foreign key relationships.

Users

| column name | data type | details               |
| ------------| --------- | ----------------------|
| id          | integer   |not null, primary key  |
| username | string | not null, indexed |
| email | string | 
| session_token | string | not null, indexed |

Events 

| column name | data type | details               |
| ------------| --------- | ----------------------|
| id | integer | not null, primary key |
| title | string | not null |
| creator_id | integer | not null, index, foreign key|

creator_id references users

Bookmarks 

| column name | data type | details               |
| ------------| --------- | ----------------------|
| id | integer | not null, primary key |
| user_id | integer | not null, indexed, foreign key | 
| event_id | integer | not null, index, foreign key |


