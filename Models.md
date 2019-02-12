# Author
```
user: OneToOneField(User)
    * Use the Django User model
github_url: CharField()

```
# FriendRequests
```
requester: ForeignKey(Author)
requestee: ForeignKey(Author)
status: BooleanField(default=False)
acknowledged: BooleanField(default=False)
  * If acknowledged == True, hide friend request.
```
# Post
```
author: ForeignKey(Author)
private: BooleanField(default=True)
   * US Author 9 - "Can be public"
text: TextField()

```
# Comments
```
post: ForeignKey(Post)
commenter: ForeignKey(Author)
text: TextField()
```

# Server
```
name: CharField()
host: CharField()
```



