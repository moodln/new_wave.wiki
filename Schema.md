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
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |

+ index on `name, unique: true`
+ index on `user_id` 
+ index on `song_id` 
+ index on `follower_id` 
+ `user_id` references `users`
+ `song_id` references `songs`
+ `follower_id` references `users`

// `Artists` will have a `genres` association and a `songs` association, through the `artist_id` in the `genres` and `songs` tables, respectively 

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
