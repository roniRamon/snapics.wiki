# React Component Hierarchy with Wireframes

* `Root`
  * `App`
    * `NavBar`
    * `Mainpage`
    * `Footer`

# NavBar

* `NavBar`
  * Components:
    * `SessionButtonsContainer` + `SessionButtons`
      * State: `session`

# Photos
* `PhotoIndexContainer` + `PhotoIndex`
  * Route:
  * State: `Photos`, `Users`
  * Components:
    * `PhotoIndexItem`
    * State: `Photos[:id]`, `User[:id]`


* `PhotosShowContainer` + `PhotoShow`
  * Routes: 
  * State: `Photos[:id]`, `Users[:id]`, Comments[:id]
  * Components:
    * `PhotoIndexItem`
      * State: `Photos[:id]`, `User[:id]`, Comments[:id]

(same view as dashboard, but with different photos from the redux store)

* `PhotoFormContainer` + `PhotoForm`
  * Routes:
  * State:

# Albums

* `AlbumShowContainer` + `AlbumIndex`
  * Routes: 
  * State: `Album`, `Users`
  * Components:
    * `AlbumIndexItem`
      * State: `album[:id]`, `User[:id]`

* `AlbumShowContainer` + `AlbumShow`
  * Route: 
  * State: `albums[:id]`, `users[:id]`, `photos`

* `AlbumFormContainer` + `AlbumForm`
  * Routes:
  * State:

# Tags
  * `TagIndexContainer` + `TagIndex`
    * Routes:
    * State: `photos`

# Session
* `SessionFormContainer` + `SessionForm`
  * Route: 
  * State: errors.login

  