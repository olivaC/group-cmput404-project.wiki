- [Author](https://github.com/olivaC/group-cmput404-project/wiki/Web-Service-API-&-Documentation#author)
- [Post](https://github.com/olivaC/group-cmput404-project/wiki/Web-Service-API-&-Documentation#post)
- [Comment](https://github.com/olivaC/group-cmput404-project/wiki/Web-Service-API-&-Documentation#comment)
- [Friend Request/Following](https://github.com/olivaC/group-cmput404-project/wiki/Web-Service-API-&-Documentation#friend-request)

# Author

## /api/author/{author_uuid}
[GET]

View author profile. Visible to public.

## /api/author/
[GET, POST]

View currently authenticated Author's profile.

POST:
- username: Text
- bio: Text
- github_url: Text
- first_name: Text
- last_name: Text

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


## /api/author-posts/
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
[GET, POST]

GET: View all comments for a post.
POST: Add a comment to post if the current user is authenticated. 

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

## api/unfollow/{author_uuid}/
[POST]

Unfollows another author, and removes from their Friend list if they are mutual friends.
Returns Empty or Error

POST:
- author_uuid: UUID/String 

## api/friends/
[GET]

Returns all authors the currently authenticated author is mutual friends with.

## api/following/
[GET]

Returns all authors the currently authenticated author is following.

## api/followers/
[GET]

Returns all authors following the currently authenticated author.



