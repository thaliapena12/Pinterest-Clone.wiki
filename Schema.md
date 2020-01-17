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
|title           |string      |not null, indexed 
| description      | string      |   not null|  
| author_id      | integer      |   not null, indexed, foreign key|
|created_at     |datetime    |   not null|
|updated_at     |datetime    |   not null|

* author_id references users
* index on author_id

## Board
|column name    |data type      | details |
| ------------- |:-------------:| -----:|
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
|board_id          |integer  |not null, indexed, foreign key   
|pin_id      | integer      |   not null, indexed, foreign key|
|created_at     |datetime    |   not null|
|updated_at     |datetime    |   not null|

* board_id references board
* pin_id references pins
* index on board_id
* index on pin_id


