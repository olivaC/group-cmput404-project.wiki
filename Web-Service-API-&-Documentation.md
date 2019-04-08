* [Documentation](https://github.com/olivaC/group-cmput404-project/wiki/Web-Service-API-&-Documentation#documentation)
    * [Server Admin](https://github.com/olivaC/group-cmput404-project/wiki/Web-Service-API-&-Documentation#server-admin)
        * [Authorizing New Local Users](https://github.com/olivaC/group-cmput404-project/wiki/Web-Service-API-&-Documentation#authorizing-new-local-users)
        * [Adding a Remote Server](https://github.com/olivaC/group-cmput404-project/wiki/Web-Service-API-&-Documentation#adding-a-remote-server)
        * [Limit Remote Server Access](https://github.com/olivaC/group-cmput404-project/wiki/Web-Service-API-&-Documentation#limit-remote-server-access)
        * [Restrict Remote Server to Retrieve Posts](https://github.com/olivaC/group-cmput404-project/wiki/Web-Service-API-&-Documentation#limit-remote-server-access)
        * [Restrict Remote Server to Retrieve Images](https://github.com/olivaC/group-cmput404-project/wiki/Web-Service-API-&-Documentation#restrict-remote-server-to-retrieve-images)
        * [Remove Remote Server ](https://github.com/olivaC/group-cmput404-project/wiki/Web-Service-API-&-Documentation#remove-remote-server-access)
* [Web Service API](https://github.com/olivaC/group-cmput404-project/wiki/Web-Service-API-&-Documentation#web-service-api)
    * [Author](https://github.com/olivaC/group-cmput404-project/wiki/Web-Service-API-&-Documentation#author)
    * [Post](https://github.com/olivaC/group-cmput404-project/wiki/Web-Service-API-&-Documentation#post)
    * [Comment](https://github.com/olivaC/group-cmput404-project/wiki/Web-Service-API-&-Documentation#comment)
    * [Friend](https://github.com/olivaC/group-cmput404-project/wiki/Web-Service-API-&-Documentation#friend)

# Documentation

## Server Admin

### Authorizing New Local Users
- On Django Admin find the new user.
- Go to Users and check the ```Active``` field for the remote server.
- Save

###  Adding a Remote Server 

- On Django admin add a new user for the remote server.
- Go to Authors and delete the author connected to the user. 
- Go to Servers and create a new Server.
    - ```Hostname:``` is the web service of the remote server 
    - ```User:``` is the User model that a remote server uses to connect.
    - ```Username:``` is the remote server's credentials to connect to their server using Basic Auth.
        - Leave this empty if you don't want to connect to their server.
    - ```Password:``` is the remote server's credentials to connect to their server using Basic Auth.
        - Leave this empty if you don't want to connect to their server. 
- Save

### Limit Remote Server Access

- Go to Users and uncheck the ```Active``` field for the remote server.
- Save

### Restrict Remote Server to Retrieve Posts
- Go to the Servers and choose the remote server
- Check "No posts"
- Save

### Restrict Remote Server to Retrieve Images
- Go to the Servers and choose the remote server
- Check "No images"
- Save

### Remove Remote Server Access
- Go to Users and delete the user for the remote server.


# Web Service API
**Webservice URL: {service}**  
 ```https://young-plains-33934.herokuapp.com/api/```
 
* [Author](https://github.com/olivaC/group-cmput404-project/wiki/Web-Service-API-&-Documentation#author)
* [Post](https://github.com/olivaC/group-cmput404-project/wiki/Web-Service-API-&-Documentation#post)
* [Comment](https://github.com/olivaC/group-cmput404-project/wiki/Web-Service-API-&-Documentation#comment)
* [Friend](https://github.com/olivaC/group-cmput404-project/wiki/Web-Service-API-&-Documentation#friend)


### **__All API requests need Basic Authentication or Session Authentication (If a user in our system)__**  
**[REMOTE]**: Another server using Basic Authentication from credentials created by an Admin.  
**[LOCAL]**: An actual user logged in to the system using an authenticated account.

## Author

| Request  | Type  | Description |Active
|---|---|---|---|
|```{service}/author/``` | GET | Shows list of all authors in the system|✓|
|```{service}/author/{author_uuid}```|GET|Shows an author's profile |✓|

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

## Post

| Request  | Type  | Description | Active
|---|---|---|---|
|```{service}/posts``` | GET | As a local author, see all public and foreign public posts. As a remote user, only see the public posts locally on the server.  If a remote user, send the request header X-AUTHOR-ID:{AUTHOR_UUID}|✓
|```{service}/posts/{Post_UUID}``` | GET | View a single post.|✓
|```{service}/posts/{Post_UUID}``` | PUT | Update a single post if the original author, or create post if Post_UUID doesn't exist.|✓
|```{service}/posts``` | POST | Post as a local author|✓
|```{service}/author/posts``` | GET | Get all posts as an authenticated author. If a remote user, send the request header ```X-AUTHOR-ID:{AUTHOR_UUID}``` |✓

```
{service}/author/posts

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
            "visibleTo":[],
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

## /post/{post_uuid}
[GET]  
[LOCAL]

Returns JSON representation of an unlisted post. Visible to the public. 
Return 404 if not unlisted. 

# Comment

| Request  | Type  | Description | Active
|---|---|---|--|
|```{service}/post/{post_uuid}/comments```|GET| View all comment for a specific post|✓
|```{service}/post/{post_uuid}/comments```|POST| Post a comment to a post|✓

```
POST {service}/post/{post_uuid}/comments 
Send JSON as POST body

{
	"query": "addComment",
	"post":"https://cmput404group10.herokuapp.com/api/posts/3e1d157e-821f-4b37-93af-29a229838f84",
	"comment":{
	    "author":{
                   "id":"https://cmput404group10.herokuapp.com/api/author/1eecf55f-6ac4-466f-9083-e83df2b84abc",
		   "host":"https://cmput404group10.herokuapp.com/api/",
		   "displayName":"Greg Johnson",
                   "url":"https://cmput404group10.herokuapp.com/api/author/1eecf55f-6ac4-466f-9083-e83df2b84abc",
		   "github": "http://github.com/gjohnson"
	   },
	   "comment":"Sick Olde English",
	   "contentType":"text/markdown",
	   "published":"2019-04-02T00:28:59.098936Z",
	   "id":"3e1d157e-821f-4b37-93af-29a229838f84"
	}
}
```

# Friend
| Request  | Type  | Description | Active
|---|---|---|--|
|```{service}/author/{author_uuid}/friends/```|GET| View all friends of an author|✓
|```{service}/author/{author_uuid}/friends```|POST| Ask service if anyone in list is a friend|✓
|```{service}/author/{author_1_uuid}/friends/{author_2_uuid}```|GET| Ask if 2 authors are friends|✓ 
|```{service}/friendrequest```|POST| Send a friend request in a JSON POST body.|✓
```
GET {service}/author/{author_uuid}/friends/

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

```
GET {service}/author/{author_1_uuid}/friends/{author_2_uuid}

{
    "query": "friends",
    "friends": true,
    "authors": [
        "https://young-plains-33934.herokuapp.com/author/275b2c25-ea14-44e3-8e6a-35ed94abcd62",
        "https://young-plains-33934.herokuapp.com/author/0d875c5d-d6d4-4a8c-a185-5446b24c880a"
    ]
}
```

```
{
POST {service}/friendrequest
JSON body

	"query":"friendrequest",
	"author": {
            "id": "https://young-plains-33934.herokuapp.com/api/author/4dfcf759-73bf-4433-81ac-ee42bf57b1ce",
            "host": "https://young-plains-33934.herokuapp.com/api/",
            "displayName": "johndoe",
            "url": "https://young-plains-33934.herokuapp.com/api/author/4dfcf759-73bf-4433-81ac-ee42bf57b1ce"
        },
       "friend": {
            "id": "https://young-plains-33934.herokuapp.com/api/author/0d875c5d-d6d4-4a8c-a185-5446b24c880a",
            "host": "https://young-plains-33934.herokuapp.com/api/",
            "displayName": "Prince123",
            "url": "https://young-plains-33934.herokuapp.com/api/author/0d875c5d-d6d4-4a8c-a185-5446b24c880a"
       },
}
```




