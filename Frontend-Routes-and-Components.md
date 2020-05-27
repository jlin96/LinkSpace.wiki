# Frontend Routes and Components

Our components are organized as follows:

* Root
  * App
    * Header
      * SearchBar 
      * NewsFeedNav
      * UserNav
    * (main component goes here)  

The routes defined below, defined in `App`, will render after `Header`:

* `/`
  * `Splash`
    * `LoginForm`
    * `SignupForm`
  * `NewFeed`
    * `PostForm`
    * `PostIndex`
      * `PostIndexItem`
        * `CommentIndex`
          * `CommentIndexItem`
          * `CommentForm`

* `/users/:userId`
  * `Profile`
    * `ProfileHeader`
      * `CoverPhoto`
      * `ProfilePicture`
      * `ProfileNavBar`
        * `FriendRequest`
      * `ProfilePost`
        * `PostForm`
        * `PostIndex`
          * `PostIndexItem`
            * `CommentIndex`
              * `CommentIndexItem`
              * `CommentForm`

* `/users/:userId/friends`
  * `ProfileHeader`
    * `CoverPhoto`
    * `ProfilePicture`
    * `ProfileNavBar`
  * `FriendsList`



 
   