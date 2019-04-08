# Author
```
    user = models.OneToOneField(User, related_name='user', on_delete=models.CASCADE, blank=True, null=True)
    username = models.CharField(max_length=50, unique=True, blank=True, null=True)
    bio = models.TextField(blank=True, null=True)
    host_url = models.URLField(blank=True, null=True)  # Url of different hosts
    github_url = models.CharField(max_length=100, blank=True, null=True)  # Optional
    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False, blank=False)
    url = models.CharField(max_length=150, blank=True, null=True)
    friends = models.ManyToManyField("self", blank=True, related_name='author_friends')
    image = models.ImageField(upload_to='profile_pics', blank=True)

```
# FriendRequests
```
    author = models.ForeignKey(Author, related_name='to_user', on_delete=models.CASCADE)
    friend = models.ForeignKey(Author, related_name='from_user', on_delete=models.CASCADE)
    timestamp = models.DateTimeField(auto_now_add=True)
```

# Post
```
    author = models.ForeignKey(Author, related_name='authorPost', on_delete=models.CASCADE)
    published = models.DateTimeField(auto_now=True)
    title = models.CharField(max_length=100, blank=True, null=True)
    description = models.CharField(max_length=50, blank=True, null=True)  # brief description
    visibility = models.CharField(max_length=100, choices=POST_PRIVACY, default='Private')
    visibleTo = models.ManyToManyField(Author, blank=True, related_name='visibleTo')
    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False, blank=False)
    content = models.TextField(default="")
    contentType = models.CharField(max_length=100, choices=POST_CONTENT_TYPE, default='Plain Text')
    unlisted = models.BooleanField(default=False)

```
# Comments
```
    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False, blank=False)
    post = models.ForeignKey(Post, related_name='CommentPost', on_delete=models.CASCADE)
    author = models.ForeignKey(Author, related_name='authorComment', on_delete=models.CASCADE)
    comment = models.TextField(default="")
    contentType = models.CharField(max_length=100, choices=POST_CONTENT_TYPE, default='Plain Text')
    published = models.DateTimeField(auto_now=True)
```

# Server
```
    hostname = models.CharField(max_length=50, unique=True, blank=True, null=True)
    user = models.OneToOneField(User, related_name='server_user', on_delete=models.CASCADE, blank=True, null=True)
    username = models.CharField(max_length=50, unique=True, blank=True, null=True)
    password = models.CharField(max_length=50, unique=True, blank=True, null=True)
    no_posts = models.BooleanField(default=False)
    no_images = models.BooleanField(default=False)
```
# Remote Comments
```
    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False, blank=False)
    post = models.ForeignKey(Post, related_name='RemoteCommentPost', on_delete=models.CASCADE)
    server = models.ForeignKey(Server, related_name="RemoteServer", on_delete=models.CASCADE)
    author = models.URLField(blank=True, null=True)
    comment = models.TextField(default="")
    contentType = models.CharField(max_length=100, choices=POST_CONTENT_TYPE, default='Plain Text')
    published = models.DateTimeField()
```

# Remote Friend Requests
```
    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False, blank=False)
    author = models.URLField(blank=True, null=True)  # id
    host = models.URLField(blank=True, null=True)  # host
    displayName = models.CharField(max_length=50, unique=True, blank=True, null=True)  # display name
    url = models.URLField(blank=True, null=True)
    friend = models.ForeignKey(Author, related_name='RemoteFriend', on_delete=models.CASCADE)  # Always a local author
    timestamp = models.DateTimeField(auto_now_add=True)
    server = models.ForeignKey(Server, related_name="RemoteFriendServer", on_delete=models.CASCADE)
```
# Pending Remote Friend
```
    author = models.ForeignKey(Author, related_name="sender", on_delete=models.CASCADE, null=True)
    host = models.URLField(blank=True, null=True)  # host
    displayName = models.CharField(max_length=50, unique=True, blank=True, null=True)  # display name
    url = models.URLField(blank=True, null=True)
    friend = models.URLField(blank=True, null=True)
    server = models.ForeignKey(Server, related_name='pending_remote_server', on_delete=models.CASCADE, null=True)

```

# Remote Friend
```
    author = models.ForeignKey(Author, related_name="author_re", on_delete=models.CASCADE, null=True)
    host = models.URLField(blank=True, null=True)  # host
    displayName = models.CharField(max_length=50, unique=True, blank=True, null=True)  # display name
    url = models.URLField(blank=True, null=True)
    friend = models.URLField(blank=True, null=True)
    server = models.ForeignKey(Server, related_name='remote_server', on_delete=models.CASCADE, null=True)
```

