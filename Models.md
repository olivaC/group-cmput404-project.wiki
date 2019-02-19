# Author
```
user: OneToOneField(User)
    * Use the Django User model if a local user
username: CharField()
host_url: UrlField()
github_url: UrlField() # optional

```
# FriendRequests
```
requester: ForeignKey(Author)
requestee: ForeignKey(Author)
dateCreated: DateTimeField(auto_now_add=True)
status: BooleanField(default=False)
acknowledged: BooleanField(default=False)
  * If acknowledged == True, hide friend request.
```
# Friends
```
dateCreated: DateTimeField(auto_now_add=True)
author: ForeignKey(Author)
friend: ForeignKey(Author)
```

# Post
```
author: ForeignKey(Author)
dateCreated: DateTimeField(auto_now_add=True)
private: BooleanField(default=True)
   * US Author 9 - "Can be public"
text: TextField()

```
# Comments
```
post: ForeignKey(Post)
dateCreated: DateTime(default=DateTime.now())
commenter: ForeignKey(Author)
text: TextField()
```

# Server
```
name: CharField()
host: CharField()
```



