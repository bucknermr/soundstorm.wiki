# Routes
---------------
## HTML
---------------
* `GET / StaticPagesController#root`

## API Endpoints
---------------
### users
* `GET /api/users` -- returns all users info    // may be unnecessary
* `POST /api/users` -- signup
* `GET /api/users/:id` -- returns user info for user show page

### session
* `POST /api/session` -- login
* `DELETE /api/session` -- logout

### tracks
   // separate request for track info and for playing a track? what does this look like?
* `GET /api/tracks` -- returns tracks info for tracks index
* `GET /api/tracks/:id` -- returns track info for track show page (including comments)
* `POST /api/tracks` -- creating a track
* `PATCH /api/tracks/:id` -- edit track info
* `DELETE /api/tracks/:id` -- delete a track

### comments
* `POST /api/tracks/:id/comments` -- create comment
* `PATCH /api/tracks/:id/comments` -- edit comment
* `DELETE /api/tracks/:id/comments/` -- delete comment

### follows (bonus)
* `POST /api/follows/` -- follow a user
* `DELETE /api/follows/` -- unfollow a user

## Frontend Routes
---------------
`/` homepage
`/users/:id` user show page
`/tracks/:id` track show page



