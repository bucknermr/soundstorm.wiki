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
    * State: `session`, `tracks`, `users`, `comments` (bonus: `likes`)
  * `FollowSidebarContainer` + `FollowSidebar`
    * State: `follows` + `session`

## Homepage
* Components
  * `ArtistIndexContainer` + `ArtistIndex`
    * State: `artists` + `session`


