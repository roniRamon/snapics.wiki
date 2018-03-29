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

![](https://i.imgur.com/u2eobJG.jpg)


* `PhotosShowContainer` + `PhotoShow`
  * Routes: 
  * State: `Photos[:id]`, `Users[:id]`, Comments[:id]
  * Components:
    * `PhotoIndexItem`
      * State: `Photos[:id]`, `User[:id]`, Comments[:id]

(same view as dashboard, but with different photos from the redux store)

![](https://i.imgur.com/nDpaseA.jpg)

* `PhotoFormContainer` + `PhotoForm`
  * Routes:
  * State:

![](https://i.imgur.com/PKLA1c0.jpg)

# Albums

* `AlbumIndexContainer` + `AlbumIndex`
  * Routes: 
  * State: `Album`, `Users`
  * Components:
    * `AlbumIndexItem`
      * State: `album[:id]`, `User[:id]`

![](https://i.imgur.com/P8N60Rj.jpg)

* `AlbumShowContainer` + `AlbumShow`
  * Route: 
  * State: `albums[:id]`, `users[:id]`, `photos`

* `AlbumFormContainer` + `AlbumForm`
  * Routes:
  * State:

![](https://i.imgur.com/GdPG6T3.jpg)

# Tags
  * `TagIndexContainer` + `TagIndex`
    * Routes:
    * State: `photos`

# Session
* `SessionFormContainer` + `SessionForm`
  * Route: 
  * State: errors.login

![Start session](https://i.imgur.com/kMdM8rc.jpg)

![start session form](https://i.imgur.com/8GBxCDS.jpg)

  