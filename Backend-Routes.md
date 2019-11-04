## HTML

-   `GET /`  `StaticPagesController#root`

## API Endpoints

`users`

-   `GET /api/users`  - sign up page
-   `POST /api/users`  - sign up

`session`

-   `POST /api/session`  - log in
-   `DELETE /api/session`  - log out

`Post`

-   `GET /api/posts`  - returns relevant posts 
-   `GET /api/post/:id`  - returns post
-   `POST /api/posts`  - creates a post
-   `PATCH /api/post/:id`  - edit a post
-   `DELETE /api/post/:id`  - remove a post

`likes`

-   `POST /api/post/:post_id/likes`  - like a post
-   `DELETE /api/post/:post_id/likes`  - unlike a post

`Comments`


-   `POST /api/post/:id/comments`  - creates a post
-   `PATCH /api/post/:id/comment/:id`  - edit a post
-   `DELETE /api/post/:id/comment/:id`  - remove a post