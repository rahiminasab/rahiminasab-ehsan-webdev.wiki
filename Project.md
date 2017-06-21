**Problem Statement:**

Telegram is a messaging app which is very popular and in Iran and has millions of users there. Telegram has many features, of which the one that I am interested in is Telegram channels. A user can create a channel in which he can post any text/image/video or ... of any topic of his own interest. Other users can join a channel as audiences and they can only read the posts and there can be no social interactions like commenting on each post. 

**Solution:**

I want to use Telegram Bot API in order to retrieve the posts from those channels who have my bot as a member. Then with this data at hand, I want to build a web application in which users can join their favorite channels in order to have social interactions on the channel posts.

**Potential Domain Objects:**
 
1. Channel
2. Channel Post
3. Comment

**Potential Human Users:**

1. Super Admin
2. Regular Users

**Accomplished goals for each type of user**

1. Super Admin:
* having control over thousands of telegram channels.
2. Regular Users:
* give feedback on each channel post.
* read other members feedback for a channel post.
* maintain their favorite channels in one place.

**User relations with other users**
1. Super Admin
* add/update/delete/suspend regular users.
2. Regular user
* give feedback/comments for other regular users' comments on each channel post.

**User relations with other domain objects**
1. Super Admin
* adds/deletes/updates/suspends channels.
* delete channel posts.
* add/delete comments.

2. Regular user
* add/delete their own comments on channel posts in any channel.

**Domain object relations with other domain objects**
* channel contains many channel posts
* channel post contains many comments
* comment contains many comment.



