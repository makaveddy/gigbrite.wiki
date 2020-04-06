# Frontend Routes

* `Root`
    * `App`
        * `NavBar`
        * (main component goes here) 
        * `Footer`
The following routes, defined in App, will render components between NavBar and Footer.

* `/`
    * `Splash`
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/users/:userId`
    * `ProfileComponent`
    * `EventIndex`
      * `EventIndexItem`
* `/events`
    * `EventIndex`
* `/events/new`
    * `EventForm`
* `/events/:eventId`
    * `EventShow`
* `/events/:eventId/edit`
    * `EventForm`
* `/users/:userId/bookmarks`
    * `BookmarkIndex`
* `/users/:userId/bookmarks/:bookmarkId`
    * `BookmarkShow`
