# SoundStorm Component Hierarchy

## General
* `App`
  * `NavBar`
  * `MainPage`
  * `Footer`

## NavBar
* Components
  * `NavButtonsContainer` + `NavButtons`
    * State: `session` + `user`

## Login + Signup Views
* Components
  * `SessionFormContainer` + `SessionForm`
    * State: `session`

## Artist View
* Components
  * `TracksIndexContainer` + `TracksIndex`
    * State: `session`, `tracks`, `users`, `likes` and/or `comments`
  * `FollowSidebarContainer` + `FollowSidebar`
    * State: `follows` + `session`

## 


