## Pinterest Database Schema

## Users
|column name    |data type      | details |
| ------------- |:-------------:| -----:|
| id            |int            |not null, primary key
| username      | string        |not null, indexed, unique |
| password_digest| string       |    not null|
| session_token  | string        |not null, indexed, unique |

*index on username, unique: true

*index on session_token, unique: true

## Pins
|column name    |data type      | details |
| ------------- |:-------------:| -----:|
| id            |int            |not null, primary key
|title           |string      |not null, indexed 
|url           |string      |not null 
| description      | string      |   not null|  
| author_id      | integer      |   not null, indexed, foreign key|
|created_at     |datetime    |   not null|
|updated_at     |datetime    |   not null|

* author_id references users
* index on author_id

## Board
|column name    |data type      | details |
| ------------- |:-------------:| -----:|
| id            |int            |not null, primary key
|name           |string   |not null, indexed   
| author_id      | integer      |   not null, indexed, foreign key|
| private    | boolean      |   false|
|created_at     |datetime    |   not null|
|updated_at     |datetime    |   not null|

* author_id references users
* index on author_id

## board_pins
|column name    |data type      | details |
| ------------- |:-------------:| -----:|
| id            |int            |not null, primary key
|board_id          |integer  |not null, indexed, foreign key   
|pin_id      | integer      |   not null, indexed, foreign key|
|created_at     |datetime    |   not null|
|updated_at     |datetime    |   not null|

* board_id references board
* pin_id references pins
* index on board_id
* index on pin_id


## UserFollows

|column name    |data type      | details |
| ------------- |:-------------:| -----:|
| id            |int            |not null, primary key
|follower_id      | integer      |   not null, indexed|
|user_followed_id |integer    |   not null, indexed|
|created_at     |datetime    |   not null|
|updated_at     |datetime    |   not null|

* index on follower_id, unique: true

* index on user_followed_id, unique: true



