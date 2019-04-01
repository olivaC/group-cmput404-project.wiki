# Webservice URL: {service}
 ```https://young-plains-33934.herokuapp.com/api/```
 
- [Author](https://github.com/olivaC/group-cmput404-project/wiki/Web-Service-API-&-Documentation#author)
- [Post](https://github.com/olivaC/group-cmput404-project/wiki/Web-Service-API-&-Documentation#post)
- [Comment](https://github.com/olivaC/group-cmput404-project/wiki/Web-Service-API-&-Documentation#comment)
- [Friend Request/Following](https://github.com/olivaC/group-cmput404-project/wiki/Web-Service-API-&-Documentation#friend-request)

### **__All API requests need Basic Authentication or Session Authentication (If a user in our system)__**  
**[REMOTE]**: Another server using Basic Authentication from credentials created by an Admin.  
**[LOCAL]**: An actual user logged in to the system using an authenticated account.

# Author

| Request  | Type  | Description |
|---|---|---|
|```{service}/author/``` | GET | Shows list of all authors in the system|
|```{service}/author/{author_uuid}```|GET|Shows an author's profile |

```
{service}/author/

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
```
{service}/author/{author_uuid}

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
[GET]  
[REMOTE, LOCAL]

All public posts on the server.


## /api/author/posts
[GET]

All authenticated Authors' posts.

**If a remote user, send the request header**  ```X-AUTHOR-ID:{AUTHOR_UUID}``` 

```
{
    "query": "posts",
    "posts": [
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
            "title": "title",
            "description": "what is description for?",
            "contentType": "text/plain",
            "content": "contents adskj fdslajf sdakljf dsa",
            "published": "2019-03-22T00:49:44.328510Z",
            "visibility": "PUBLIC",
            "unlisted": false,
            "id": "53ec6f9a-2148-465e-988b-9534315ec94d",
            "comments": []
        },
        {
            "author": {
                "id": "https://young-plains-33934.herokuapp.com/api/author/f4f392b8-3dd5-453e-8abb-395c82a5c1c4",
                "host": "https://young-plains-33934.herokuapp.com/api/",
                "displayName": "carrol",
                "github": "https://github.com/carrolji",
                "url": "https://young-plains-33934.herokuapp.com/api/author/f4f392b8-3dd5-453e-8abb-395c82a5c1c4",
                "firstName": "carrol",
                "lastName": "jirakul",
                "bio": "hi"
            },
            "title": "Public post",
            "description": "test",
            "contentType": "text/plain",
            "content": "test",
            "published": "2019-03-21T23:55:34.948678Z",
            "visibility": "PUBLIC",
            "unlisted": false,
            "id": "b701f3f5-2c04-4c47-981b-03443815d1fa",
            "comments": []
        },
       ...
   }
}
```

## /api/posts/{post_uuid}
[GET]  
[REMOTE, LOCAL]

Single post view.

```
{
    "query": "posts",
    "posts": [
        {
            "author": {
                "id": "https://young-plains-33934.herokuapp.com/api/author/275b2c25-ea14-44e3-8e6a-35ed94abcd62",
                "host": "https://young-plains-33934.herokuapp.com/api/",
                "displayName": "JaneD",
                "github": null,
                "url": "https://young-plains-33934.herokuapp.com/api/author/275b2c25-ea14-44e3-8e6a-35ed94abcd62",
                "firstName": "Jane",
                "lastName": "D"
            },
            "title": "First Public Post",
            "description": "Everyone should see",
            "contentType": "text/plain",
            "content": "Everyone should be able to see this when they first register and log in even if they aren't friends with me. Leave a comment if you can see it!",
            "published": "2019-03-21T17:37:36.713114Z",
            "visibility": "PUBLIC",
            "unlisted": false,
            "id": "b9f9713b-ab5a-480b-b245-49567aaf3c9d",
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
                {
                    "author": {
                        "id": "https://young-plains-33934.herokuapp.com/api/author/cbe78c8a-2131-43bd-a41d-15dfbafe1966",
                        "host": "https://young-plains-33934.herokuapp.com/api/",
                        "displayName": "Cosh_",
                        "github": null,
                        "url": "https://young-plains-33934.herokuapp.com/api/author/cbe78c8a-2131-43bd-a41d-15dfbafe1966",
                        "firstName": "Wilton",
                        "lastName": "W"
                    },
                    "comment": "Same",
                    "contentType": "text/plain",
                    "published": "2019-03-21T18:59:29.547073Z",
                    "id": "a95aa6fe-2008-4dab-9f0d-2f7cc7bfa68d"
                },
                {
                    "author": {
                        "id": "https://young-plains-33934.herokuapp.com/api/author/70a46dcc-7e0a-4301-96c8-e9915965f08e",
                        "host": "https://young-plains-33934.herokuapp.com/api/",
                        "displayName": "A_zverev",
                        "github": null,
                        "url": "https://young-plains-33934.herokuapp.com/api/author/70a46dcc-7e0a-4301-96c8-e9915965f08e",
                        "firstName": "Alex",
                        "lastName": "Zverev"
                    },
                    "comment": "I can see it too :)",
                    "contentType": "text/plain",
                    "published": "2019-03-21T17:38:35.225885Z",
                    "id": "41a46990-066a-4faa-9358-f9de1d1e2787"
                },
            ]
        }
    ]
}
```

## /post/{post_uuid}
[GET]  
[LOCAL]

Returns JSON representation of an unlisted post. Visible to the public. 
Return 404 if not unlisted. 

# Comment

## /api/post/{post_uuid}/comments
[GET]  
[REMOTE, LOCAL]

GET: View all comments for a post.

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
[GET]  
[REMOTE, LOCAL]

All author's friends.

```
{
    "query": "friends",
    "author": "https://young-plains-33934.herokuapp.com/api/author/0d875c5d-d6d4-4a8c-a185-5446b24c880a",
    "friends": [
        "https://young-plains-33934.herokuapp.com/api/author/275b2c25-ea14-44e3-8e6a-35ed94abcd62",
        "https://young-plains-33934.herokuapp.com/api/author/b69bdc7a-ca04-48b6-be45-081244ad3109",
        "https://young-plains-33934.herokuapp.com/api/author/70a46dcc-7e0a-4301-96c8-e9915965f08e"
    ],
    "count": 3
}
```

## api/author/{author_uuid}/friends/{author_uuid2}
[GET]  
[REMOTE, LOCAL]

Checks if two local friends are friends
* Only works for local users, remote users not implemented yet. 

```
{
    "query": "friends",
    "friends": true,
    "authors": [
        "https://young-plains-33934.herokuapp.com/api/author/0d875c5d-d6d4-4a8c-a185-5446b24c880a",
        "https://young-plains-33934.herokuapp.com/api/author/275b2c25-ea14-44e3-8e6a-35ed94abcd62"
    ]
}
```

# Friend Request

## api/author/{author_uuid}/following
[GET]  
[LOCAL]

Returns an Author UUID if that Author is following the authenticated user.
* Only works for locally authenticated users. 




