# **Database Schema**

## `Users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| email       | string    | not null, unique          |
| fullName    | string    | not null,                 |
| hashedPassword    | string?   | not null,           |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |

* index on `email, unique: true`

## `GameGuides`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title     | string    | not null                |
| author      | string   |                        |
| releaseDate | dateonly  |                       |
| publisher     | string  |                       |
| coverImg    | blob      |                       |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |


## `Reviews`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| rating        | string    | not null              |
| reviewText    | text      | not null              |
| userId        | integer   | not null, foreign key |
| gameGuideId   | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated-at    | datetime  | not null              |

* `userId` references `Users` table
* `gameGuideId` references `GameGuides` table

## `statuses`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| name        | string    | not null, unique          |

* index on `email, unique: true`

## `StatusShelves`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| statusId      | integer   | not null, foreign key          |
| userId        | integer   | not null, foreign key          |
| gameGuideId   | integer   | not null, foreign key          |
| created_at    | datetime  | not null                       |
| updated-at    | datetime  | not null                       |

* `statusId` references `Statuses` table
* `userId` references `Users` table
* `gameGuideId` references `GameGuides` table

## `CustomShelves`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| name          | string    | not null, unique               |
| userId        | integer   | not null, foreign key          |
| gameGuideId   | integer   | foreign key                    |
| created_at    | datetime  | not null                       |
| updated-at    | datetime  | not null                       |

* `userId` references `Users` table
* `gameGuideId` references `GameGuides` table
* index on `name, unique: true`