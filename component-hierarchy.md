# SoundStorm Component Hierarchy

## General
* `App`
  * `NavBar`
  * `MainPage`
  * `Footer`
  * `MusicPlayer`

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

## Homepage
* Components
  * `TracksIndexContainer` + `TracksIndex`
    * State: `users`, `tracks`, `session`

## Upload / Edit Tracks Views (modal?)
* Components
  * `TrackFormContainer` + `TrackForm`
    * includes 'upload' button if creating a new song
    * State: `tracks` (current track, if editing a song)

## Footer
* Components
  * `Footercontainer` + `Footer`
    * Has links to GitHub, LinkedIn, etc.

## Music Player
* Components
  * `FooterPlayerContainer` + `FooterPlayer`
    * State: `currentTrack`
