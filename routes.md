# Routes

## HTML

* `GET / StaticPagesController#root`

## API Endpoints

### artists
* `GET /api/artists` -- returns all artists info    // may be unnecessary
* `POST /api/artists` -- signup
* `GET /api/artists/:id` -- returns user info for user show page
* BONUS: update and delete
  * `PATCH /api/artists/:id`
  * `DELETE /api/artists/:id`

### session
* `POST /api/session` -- login
* `DELETE /api/session` -- logout

### tracks
   // separate request for track info and for playing a track? what does this look like?
* `GET /api/tracks` -- returns tracks info for tracks index (takes query string?)
* `GET /api/artists/:id/tracks` -- returns tracks for specified artist
* `GET /api/tracks/:id` -- track show page (including comments)
* `POST /api/tracks` -- creating a track
* `PATCH /api/tracks/:id` -- edit track info
* `DELETE /api/tracks/:id` -- delete a track

### comments    // comments fetched with tracks show page request
* `POST /api/tracks/:id/comments` -- create comment
* `PATCH /api/comments/:id` -- edit comment
* `DELETE /api/comments/:id` -- delete comment

### follows (bonus)
* `POST /api/follows/` -- follow a user
* `DELETE /api/follows/` -- unfollow a user

## Frontend Routes
---------------
`/` homepage
`/users/:id` user show page
`/tracks/:id` track show page
