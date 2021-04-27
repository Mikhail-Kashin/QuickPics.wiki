# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.
***

## Comments
* Logged in users should be able to post, edit, delete comments on posts.
* ```POST /api/post/:id/comment```
* ```DELETE /api/post/:id/comment/:id```
* ```PATCH /api/post/:id/comment/:id```

***
## Likes
* Logged in users should be able to like and unlike all posts.
* ```POST /api/post/:id/like```
* ```DELETE /api/post/:id/like/:id```

***
## Follow
* Logged in users should be able to follow and unfollow other users.
* ```POST /api/follow```
* ```DELETE /api/follow/:id```

***
## Uploading Images
* Logged in users should be able to post an image and then be redirected to the /home route.
* ```POST /api/upload/image```
