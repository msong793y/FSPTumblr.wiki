## HTML

-   `GET /`  `StaticPagesController#root`

## API Endpoints

`users`

-   `GET /api/users`  - returns the user information of displayed chirps and for the User Search feature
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

-   `POST /api/post/:post_id/likes`  - like a chirp
-   `DELETE /api/post/:post_id/likes`  - unlike a chirp

`Comments`


-   `POST /api/post/:id/comments`  - creates a post
-   `PATCH /api/post/:id/comment/:id`  - edit a post
-   `DELETE /api/post/:id/comment/:id`  - remove a post