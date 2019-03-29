## HTML
`GET /`
  * Rendered by StaticPagesController#root
## API Endpoints
### Users
  * `GET api/users`
    - return information for users (filtered by data/params)
  * `GET api/users/:id`
    - returns information for a single user
  * `POST api/users`
    - register a new user
### Session
  * `POST api/session`
    - log in existing user
  * `DELETE api/session`
    - log out user
### Posts
  * `GET api/posts`
    - return information for posts (filtered by data/params)
  * `GET api/posts/:id`
    - returns information for a single post
  * `PATCH api/posts/:id`
    - edit a post
  * `POST api/posts`
    - create a new post
  * `DELETE api/posts/:id`
    - delete a post
### Likes
  * `POST api/posts/:post_id/likes`
    - like a post
  * `DELETE api/post/:post_id/likes`
    - unlike a post
### Follows
  * `GET api/follows`
    - return information on followers/following users (filtered by data/params)
  * `POST api/follows`
    - follow a user