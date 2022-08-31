<img width="1028" alt="Screen Shot 2022-08-31 at 10 08 38" src="https://user-images.githubusercontent.com/91162637/187738570-a869b3d2-eed8-4cf7-9365-407454c4a11a.png">

[Link](https://drawsql.app/pepperdine/diagrams/maxnote#)

# Users
| column name    | data type    | details               |
|----------------|--------------|-----------------------|
| id             | integer      | primary key, not null |
| username       | varchar(30)  | unique, not null      |
| email          | varchar(256) | unique, not null      |
| hashedPassword | varchar      | not null              |


# Notes
| column name | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | primary key, not null |
| title       | varchar(50)  | not null              |
| content     | text         |                       |
| user_id     | integer      | foreign key, not null |
| notebook_id | integer      | foreign key, not null |
| created_at   | timestamp    | not null              |
| updated_at   | timestamp    | not null              |
* `user_id` references `Users` table
* `notebook_id` references `Notebooks` table
* A user has many notes, notes belong to a user

# Notebooks
| column name | data type   | details               |
|-------------|-------------|-----------------------|
| id          | integer     | primary key, not null |
| title       | varchar(50) | unique, not null      |
| user_id     | integer     | foreign key, not null |
| created_at   | timestamp   | not null              |

* `user_id` references `Users` table
* A user has many notes, notebooks belong to a user

# Tags
| column name | data type   | details               |
|-------------|-------------|-----------------------|
| id          | integer     | primary key, not null |
| tag_name    | varchar(50) | not null              |
| user_id     | integer     | foreign key, not null |

* `user_id` references `Users` table
* a user can create many tagName, tags belong to user

# Note_Tags

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| tag_id       | integer   | foreign key,not null  |
| note_id      | integer   | foreign key, not null |

* `tag_id` references `Tags` table
* `note_id` references `Notes` table
* Tag has many notes, note belong to many tags. Tags and Notes are many to many relationship.