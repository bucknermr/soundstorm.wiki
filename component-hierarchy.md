# SoundStorm Component Hierarchy

## General
* `App`
  * `NavBar`
  * `MainPage`
  * `Footer`

## NavBar
* Components
  * `NavButtonsContainer` + `NavButtons`
    * State: `session` (i.e. `currentUser`)
  * `Logo`

## Login + Signup Views
* Components
  * `SessionFormContainer` + `SessionForm` (modal)
    * State: `session`

## Artist View
* Components
  * `TracksIndexContainer` + `TracksIndex`
    * State: `tracks`, `users`, `comments` (and bonus: `likes`), `session` (for 'edit' if on your own page)
  * `UserSidebarContainer` + `UserSidebar`
    * State: `users`, `session` (for 'edit' button if on your own page)
      * **bonus(?)**: `follows`

  * **bonus(?)**: `FollowSidebarContainer` + `FollowSidebar`
    * State: `follows` + `user` (for artist bio)

## Homepage
* Components
  * `TracksIndexContainer` + `TracksIndex`
    * State: `users`, `tracks`, `session`
