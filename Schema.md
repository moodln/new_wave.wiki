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
| `artist_id`       | integer   | indexed, foreign key                 |
| `created_at`      | datetime  | not null                             |
| `updated_at`      | datetime  | not null                             |

+ index on `email, unique: true`
+ index on `username, unique: true, limit: 15`
+ index on `name` 
+ index on `session_token, unique:true`
+ index on `artist_id`, allow_nil 

// `Users` will have an `artists_following` self-join association through the `user.id` and `artist_id` in the `users` table 

## `songs` 

| column name  | data type  | details                        |
|--------------|------------|--------------------------------|
| `id`         | integer    | not null, primary key          |
| `title`      | string     | not null, indexed              |
| `album`      | string     | not null, indexed              |
| `artist_id   | integer    | not null, indexed, foreign key |
| `created_at` | datetime   | not null                       |
| `updated_at` | datetime   | not null                       |

+ index on `title, not null`
+ index on `album, not null`
+ index on `artist_id`
+ `artist_id` references `artists`
+ has_many `genres` through `joins_table`, `song_id`


## `genres` 

| column name  | data type  | details                        |
|--------------|------------|--------------------------------|
| `id`         | integer    | not null, primary key          |
| `name`       | string     | not null, indexed              |
| `created_at` | datetime   | not null                       |
| `updated_at` | datetime   | not null                       |

+ index on `name, not null`
+ index on `song_id`
+ has_many `songs`, through `joins_table`, `genre_id`


## `song_genres_table` 

| column name  | data type  | details                        |
|--------------|------------|--------------------------------|
| `id`         | integer    | not null, primary key          |
| `song_id`    | string     | not null, indexed, foreign key |
| `genre_id`   | integer    | not null, indexed, foreign key |
| `created_at` | datetime   | not null                       |
| `updated_at` | datetime   | not null                       |
