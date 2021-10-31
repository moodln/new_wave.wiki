## HTML 
---
* `GET /` `StaticPagesController#root`

## API Endpoints 
---

## `users`

* `GET /api/users/:id` returns details of a single user, their name, email, and profile picture 
* `GET /api/users/artistsFollowing` returns artists that a user is following, based on an association within the user model
* `GET /api/users/genresLiked` returns genres that a user is following, based on the association within the genreJoins table 
* `POST /api/users` signs up a new user, returns current user information 
* `PATCH /api/users/:id` edit a user (if current user matches :id)
* `GET /api/users/search` allows for searching for users and artists (artists are users with an artist key of 'true')

## `session`

* `POST /api/session` log-in 
* `DELETE /api/session` log-out 

## `songs` 

* `GET /api/songs/albumId` returns all songs for a particular album, used for artist show page and search index
* `GET /api/songs/:id` returns information for a particular song, used for playing song on artist or home page

## `genres`

* `GET /api/genres` returns all genres, used for home page and search index
* `GET /api/genres/:id` returns information for a particular genre

