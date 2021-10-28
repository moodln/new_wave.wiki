# Schema

## `users`

| column name       | data type | details                              |
|-------------------|-----------|--------------------------------------|
| `id`              | integer   | not null, primary key                |
| `email`           | string    | not null, indexed, unique            |
| `username`        | string    | not null, indexed, unique, limit: 15 |
| `name`            | string    | not null, indexed                    |
| `password_digest` | string    | not null                             |
| `session_token`   | string    | not null, indexed, unique            |
| `artist`          | boolean   | not null, default: false             |
| `created_at`      | datetime  | not null                             |
| `updated_at`      | datetime  | not null                             |

+ index on `email, unique: true`
+ index on `username, unique: true, limit: 15`
+ index on `name` 
+ index on `session_token, unique:true`

// `Users` will have an `artists_following` association, through the `user.id` and the artists' `follower_id`

## `songs` 

| column name  | data type  | details                        |
|--------------|------------|--------------------------------|
| `id`         | integer    | not null, primary key          |
| `title`      | string     | not null, indexed              |
| `album`      | string     | not null, indexed              |
| `artist_id`  | integer    | not null, indexed, foreign key |
| `created_at` | datetime   | not null                       |
| `updated_at` | datetime   | not null                       |

+ index on `title, not null`
+ index on `album, not null`
+ index on `artist_id`
+ `artist_id` references `artists`

## `genres` 

| column name  | data type  | details                        |
|--------------|------------|--------------------------------|
| `id`         | integer    | not null, primary key          |
| `name`       | string     | not null, indexed              |
| `artist_id`  | integer    | not null, indexed, foreign key |
| `created_at` | datetime   | not null                       |
| `updated_at` | datetime   | not null                       |

+ index on `name, not null`
+ index on `artist_id`
+ `artist_id` references `artists`
