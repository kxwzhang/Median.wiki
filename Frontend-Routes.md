# Frontend Routes
The components are organized as follows:
* `Root`
   * `App`
      * `NavBar`
      * (main component goes here)
      * `Footer`
The following routes, defined in `App`, will render components between `NavBar` and `Footer`
* `/`
   * `Splash`
* `/login`
   * `SessionForm`
* `/signup`
   * `SessionForm`
* `/feed`
   * `StoryIndex`
      * `StoryIndexItem`
* `/users/:userId`
   * `UserProfile`
   * `StoryIndex`
      * `StoryIndexItem`
* `/stories/new`
   * `StoryForm`
* `/stories/:storyId`
   * `StoryShow`
   * `CommentForm`
* `/stories/:storyId/edit`
   * `StoryForm`