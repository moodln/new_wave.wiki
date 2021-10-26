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

## `artists`

| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`             | integer   | not null, primary key          |
| `name`           | string    | not null, indexed, unique      |
| `hometown`       | string    |                                |
| `tour_dates`     | integer   |                                |
| `user_id`        | integer   | not null, indexed, foreign key |
| `song_id`        | integer   | not null, indexed, foreign key |
| `follower_id`    | integer   | not null, indexed, foreign key |
| `genre_id`       | integer   | not null, indexed, foreign key |

+ index on `name, unique: true`
+ `user_id` references `users`
+ `song_id` references `songs`
+ `follower_id` references `users`
+ `genre_id` references `genres`

## `songs` 

| column name  | data type  | details                        |
|--------------|------------|--------------------------------|
| `id`         | integer    | not null, primary key          |
| `title`      | string     | not null, indexed              |
| `artist_id`  | integer    | not null, indexed, foreign key |

+ index on `title, not null`
+ `artist_id` references `artists`

## `genres` 

| column name  | data type  | details                        |
|--------------|------------|--------------------------------|
| `id`         | integer    | not null, primary key          |
| `name`       | string     | not null, indexed              |
| `artist_id`  | integer    | not null, indexed, foreign key |

+ index on `name, not null`
+ `artist_id` references `artists`
