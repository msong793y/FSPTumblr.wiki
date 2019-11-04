-   `Root`
    -   `App`
        -   `NavBar`
        -  

The following routes, defined in  `App`, will render components under the  `NavBar` 

-   `/`
    -   `Splash`
-   `/login`
    -   `SessionForm`
-   `/signup`
    -   `SessionForm`
-   `/feed`
    -   `postsIndex`
-   `/users/:userId`
    -   `ProfileComponent`
    -   `ChirpIndex`
        -   `ChirpIndexItem`
-   `/post/new`
    -   `postForm`
-   `/post/:postId`
    -   `postShow`
-   `/post/:postId/edit`
    -   `EditForm`