Component hierarchy:
* Root
  * App
    * Nav bar
    * (Main component depends on page- see below)
    * Footer

Components rendered between Nav bar and footer:
* `/`
  - Splash
* `/login`
  - SessionForm
* `/signup`
  - SessionForm
* `/dashboard`
  - PostIndex
    - PostIndexItem
* `/users/:userId`
  - Profile
  - PostIndex
    - PostIndexItem
* `posts/:postId`
  - PostShow
* `posts/:postId/edit`
  - PostForm
* `posts/new`
  - PostForm
