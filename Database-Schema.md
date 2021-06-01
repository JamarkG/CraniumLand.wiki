# Users
| column name    | data type    | details               |
|----------------|--------------|-----------------------|
| id             | int          | not null, primary key |
| username       | varchar      | not null, unique      |
| email          | varchar      | not null, unique      |
| hashedPassword | varchar      | not null              |



# Decks
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| userId      | int       | not null, foreignKey  |
| name        | varchar   | not null, unique      |
| tag         | int       | not null, foreignKey  |




# Cards
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| deckId      | int       | not null, foreignKey  |
| answer      | varchar   | not null              |
| question    | varchar   | not null              |




# Tags
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| name        | varchar   | not null              |



