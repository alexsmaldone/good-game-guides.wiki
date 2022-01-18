# **Database Schema**

![GGG database diagram](https://user-images.githubusercontent.com/89945390/150032704-19e3cc74-9379-447e-ab65-987eddd0e612.png)


## `Users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| email       | string(50)    | not null, unique          |
| fullName    | string(100)    | not null,                 |
| hashedPassword    | string   | not null,           |
| createdAt  | datetime  | not null                  |
| updatedAt  | datetime  | not null                  |

* index on `email, unique: true`

## `GameGuides`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title     | string(255)    | not null                |
| author      | string(100)   |                        |
| releaseDate | dateonly  |                       |
| publisher     | string(255)  |                       |
| coverImg    | string      |                     |
| createdAt | datetime  | not null              |
| updatedAt  | datetime  | not null              |


## `Reviews`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| rating        | integer    | not null              |
| reviewText    | text      | not null              |
| userId        | integer   | not null, foreign key |
| gameGuideId   | integer   | not null, foreign key |
| createdAt   | datetime  | not null                |
| updatedAt    | datetime  | not null              |

* `userId` references `Users` table
* `gameGuideId` references `GameGuides` table

## `Statuses`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| name        | string    | not null, unique          |
| createdAt   | datetime  | not null                |
| updatedAt    | datetime  | not null              |

* index on `email, unique: true`

## `StatusShelves`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| statusId      | integer   | not null, foreign key          |
| userId        | integer   | not null, foreign key          |
| gameGuideId   | integer   | not null, foreign key          |
| createdAt   | datetime  | not null                |
| updatedAt    | datetime  | not null              |

* `statusId` references `Statuses` table
* `userId` references `Users` table
* `gameGuideId` references `GameGuides` table

## `CustomShelves`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| name          | string(50)    | not null               |
| userId        | integer   | not null, foreign key          |
| gameGuideId   | integer   | foreign key                    |
| createdAt   | datetime  | not null                |
| updatedAt    | datetime  | not null              |

* `userId` references `Users` table
* `gameGuideId` references `GameGuides` table