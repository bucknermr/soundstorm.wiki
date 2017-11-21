# SoundStorm Component Hierarchy

## General
* `App`
  * `NavBar`
  * `MainPage`
  * `Footer`
  * `MusicPlayer`

## NavBar
* Components
  * `NavButtonsContainer`
    * `NavButtons` -- includes Logo, Home
      * `Sign in` + `Create account` when logged out
      * `userDropdown` when logged out
    * `Searchbar`
    * State: `session` (i.e. `currentUser`), location (simplified nav bar on homepage)
  * `Logo`

## Login + Signup Views (modal)
* Components
  * `SessionFormContainer` + `SessionForm`
    * State: `session`

## Homepage    

// if I get to adding follows, this page will be different upon sign in //
* Components
  * `HomeTracksIndexContainer` + `HomeTracksIndex` + `HomeTracksIndexItem`
    * State: `tracks`, `artists`, `session`

## Artist View
* Components
  * `TracksIndexContainer` + `TracksIndex` + `TracksIndexItem`
    * State: `artistDetail`, `tracks`
    * State: `tracks`, `comments`, `session` (for 'edit' if on your own page)
  * `ArtistSidebarContainer` + `ArtistSidebar`
    * State: `artistDetail`, `session` (for 'edit' button if on your own page)

## Search View
* Components

// this is for the 'everything' search, but not sure how I would implement this; might skip it for now.
  * `SearchIndexContainer` + `SearchIndex` + `SearchIndexItem`
    * `SearchIndexItem` renders either a `TrackIndexItem` or a `UserIndexItem`

  * `TracksIndexContainer` + `TracksIndex` + `TracksIndexItem`
    * State: `tracks`, `artists`, `session`
  * `ArtistsIndexContainer` + `ArtistsIndex` + `ArtistsIndexItem`
    * State: `artists`

## Track View
* Components
  * `TrackShowContainer` + `TrackShow`
    * State: `trackDetail`, `artistDetail`, `comments`, `session`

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
    * State: `ui`? (currentSong, playing, etc...)
