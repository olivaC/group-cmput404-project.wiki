- [Author](https://github.com/olivaC/group-cmput404-project/wiki/Web-Service-API-&-Documentation#author)
- [Post](https://github.com/olivaC/group-cmput404-project/wiki/Web-Service-API-&-Documentation#post)
- [Comment](https://github.com/olivaC/group-cmput404-project/wiki/Web-Service-API-&-Documentation#comment)
- [Friend Request/Following](https://github.com/olivaC/group-cmput404-project/wiki/Web-Service-API-&-Documentation#friend-request)

# All API requests need Basic Authentication or Session Authentication (If a user in our system)

# Author

## /api/author/{author_uuid}
[GET]
[REMOTE, LOCAL]

View author profile.

```
{
    "id": "https://young-plains-33934.herokuapp.com/api/author/4dfcf759-73bf-4433-81ac-ee42bf57b1ce",
    "host": "https://young-plains-33934.herokuapp.com/api/",
    "displayName": "johndoe",
    "github": null,
    "url": "https://young-plains-33934.herokuapp.com/api/author/4dfcf759-73bf-4433-81ac-ee42bf57b1ce",
    "firstName": "john",
    "lastName": "doe",
    "friends": [
        {
            "id": "https://young-plains-33934.herokuapp.com/api/f4f392b8-3dd5-453e-8abb-395c82a5c1c4",
            "host": "https://young-plains-33934.herokuapp.com",
            "displayName": "carrol",
            "url": "https://young-plains-33934.herokuapp.com/api/f4f392b8-3dd5-453e-8abb-395c82a5c1c4"
        }
    ]
}
```


## /api/author/
[GET]
[REMOTE, LOCAL]

View all active local Authors in our system.

```
{
    "author": [
        {
            "id": "https://young-plains-33934.herokuapp.com/api/author/0d875c5d-d6d4-4a8c-a185-5446b24c880a",
            "host": "https://young-plains-33934.herokuapp.com/api/",
            "displayName": "Prince123",
            "url": "https://young-plains-33934.herokuapp.com/api/author/0d875c5d-d6d4-4a8c-a185-5446b24c880a"
        },
        {
            "id": "https://young-plains-33934.herokuapp.com/api/author/70a46dcc-7e0a-4301-96c8-e9915965f08e",
            "host": "https://young-plains-33934.herokuapp.com/api/",
            "displayName": "A_zverev",
            "url": "https://young-plains-33934.herokuapp.com/api/author/70a46dcc-7e0a-4301-96c8-e9915965f08e"
        },
    ...
   ]
}
```


# Post

## /api/posts
[GET, POST, PATCH, PUT]

If logged in or authenticated: All public posts on the server + authenticated author's posts
Not logged in or no authentication header: All public posts on the server.

POST/PUT/PATCH: 
- title: Text
- content: Text
- description: Text
- contentType: Text
- visibility: Text
- unlisted: Boolean


## /api/author/posts
[GET, POST, PATCH, PUT]

All authenticated Authors' posts.


## /api/posts/{post_uuid}
[GET, DELETE]

Single post view if the currently authenticated author is the author of the post.
Can only view if authenticated or visible to author. Still need to implement visibility for other authors.

## /post/{post_uuid}
[GET]

Returns JSON representation of an unlisted post. Visible to the public. 
Return 404 if not unlisted. 

# Comment

## /api/post/{post_uuid}/comment
[GET]

GET: View all comments for a post.
POST: Add a comment to post if the current user is authenticated. 

```
{
    "query": "comments",
    "comments": [
        {
            "author": {
                "id": "https://young-plains-33934.herokuapp.com/api/author/4dfcf759-73bf-4433-81ac-ee42bf57b1ce",
                "host": "https://young-plains-33934.herokuapp.com/api/",
                "displayName": "johndoe",
                "github": null,
                "url": "https://young-plains-33934.herokuapp.com/api/author/4dfcf759-73bf-4433-81ac-ee42bf57b1ce",
                "firstName": "john",
                "lastName": "doe"
            },
            "comment": "yep",
            "contentType": "text/plain",
            "published": "2019-03-21T21:31:01.036117Z",
            "id": "8df55396-41da-42b1-b97b-6e8d72dcb9b0"
        },
     ...
    ]
}
```

# Friend
## api/author/{author_uuid}/friends

## api/author/{author_uuid/friends/

## api/author/{author_uuid}/friends/{author_uuid2}

# Friend Request

## api/follow-request/
[GET, POST, DELETE]

Follows another user and checks for a mutual follow and also unfollow.

POST: author, friend
DELETE: ID

## api/following/{author_uuid}/
[GET]

Returns an Author UUID if that Author is following the authenticated user.

## api/following/friend/{author_uuid}/
[GET]

Returns an Author UUID if both authors are mutual friends. If they are not mutual friends return empty.



