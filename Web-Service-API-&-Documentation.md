API List:  
- [Author](https://github.com/olivaC/group-cmput404-project/wiki/Web-Service-API-&-Documentation#author)
- [Post](https://github.com/olivaC/group-cmput404-project/wiki/Web-Service-API-&-Documentation#post)
- [Friend Request](https://github.com/olivaC/group-cmput404-project/wiki/Web-Service-API-&-Documentation#friend-request)

# Author

## /api/author/{author_uuid}

View author profile

# Post

## /api/posts/
[GET, POST, PATCH, PUT]

If logged in or authenticated: All public posts on the server + authenticated author's posts
Not logged in or no authentication header: All public posts on the server.


## /api/author-posts/
[GET, POST, PATCH, PUT]

All authenticated Authors' posts.


## /api/posts/{post_uuid}

Single post view.
Can only view if authenticated or visible to author. Still need to implement visibility for other authors.

# Friend Request

## api/follow-request/
[GET, POST, DELETE]

Follows another user and checks for a mutual follow and also unfollow.

POST: author, friend
DELETE: ID

