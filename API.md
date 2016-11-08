# API

## /user

### /user/ 
#### POST. Add a new user

Add a new user if does not exist

| param | desc |
| --- | --- |
| login | username for login |
| name | full name of the user |

Errors:

Errors:
* 500: Server error. Cannot access to the database
* 400: Bad parameters
* 409: User already exists

### /user/list
#### GET. List users

List users in the system based on a query. if no query, lists all users

| param | desc |
| --- | --- |
| q | Optional. JSON query to be used. default {} |

Errors:
* 500: Server error. Cannot access to the database

### /user/:id
#### GET. User information

Get the information of one of the users

Errors:
* 500: Server error. Cannot access to the database
* 404: User not found

### /user/:id
#### DELETE. Remove a user

Mark user as deleted. The user will not be able to login or do any other action

Errors:
* 500: Server error. Cannot access to the database
* 404: User not found

## /game

### /game/ 
#### POST. Add a new game

Add a new game in the system linked to its owner. The name has to be unique in the system.

| param | desc |
| --- | --- |
| name | Name of the game |
| owner | owner of the game (_id) |

Errors:

Errors:
* 500: Server error. Cannot access to the database
* 400: Bad parameters
* 409: Game already exists

### /game/list
#### GET. List games

List games in the system based on a query. if no query, lists all games

| param | desc |
| --- | --- |
| q | Optional. JSON query to be used. default {} |

Errors:
* 500: Server error. Cannot access to the database

### /game/:id
#### GET. Game information

Get the information of one of the games

Errors:
* 500: Server error. Cannot access to the database
* 404: Game not found

### /game/:id
#### DELETE. Remove a game

Mark a game as deleted.

Errors:
* 500: Server error. Cannot access to the database
* 404: Game not found
