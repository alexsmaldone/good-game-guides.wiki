# **Database Schema**

## `users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| email       | string    | not null, unique          |
| fullName    | string    | not null,                 |
| hashedPassword    | string?   | not null,           |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |

* index on `email, unique: true`

## `gameGuides`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title     | string    | not null              |
| author      | string   |  |
| releaseDate     | dateonly    |           |
| publisher     | string    |             |
| coverImg    | blob      |               |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |


## `reviews`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| rating      | string    | not null              |
| reviewText        | text   | not null |
| userId | integer   | not null, foreign key |
| gameGuideId | integer | not null, foreign key |
| created_at    | datetime  | not null              |
| updated-at    | datetime  | not null              |

* `userId` references `users` table
* `gameGuideId` references `gameGuides` table

## `statuses`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| name       | string    | not null, unique          |

* index on `email, unique: true`

## `statusShelves`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| statusId      | integer   | not null, foreign key          |
| userId        | integer   | not null, foreign key          |
| gameGuideId   | integer   | not null, foreign key          |
| created_at    | datetime  | not null                       |
| updated-at    | datetime  | not null              |

* `statusId` references `statuses` table
* `userId` references `users` table
* `gameGuideId` references `gameGuides` table

## `customShelves`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| name          | string    | not null, unique               |
| userId        | integer   | not null, foreign key          |
| gameGuideId   | integer   | foreign key                    |
| created_at    | datetime  | not null              |
| updated-at    | datetime  | not null              |

* `userId` references `users` table
* `gameGuideId` references `gameGuides` table
* index on `name, unique: true`