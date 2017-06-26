When alice logs in, She will be redirected to TeleFeed's HOME (1).
(1)
HEADER (header is fixed everywhere so I just mention it here once): 
    She can always navigate to her profile by clicking on 'Profile' or logout by clicking on 'Logout' at right side of the header (or in collapsed button for smaller views). also clicking on the brand will always redirect to HOME. back button is also most of the times appears if needed.
HOME:
     She can search for Telegram channels in the search bar at the middle. (As the number of channels that have my bot are limited, enter the search term ".*" without quotes to list all the persisted channels.[I didn't escaped regs on purpose!]). she will be redirected to (2) CHANNEL-LIST on smaller views, or (4) DETAILED-CHANNEL-LIST on larger views.

(2) 
CHANNEL-LIST:
alice views her search result here. On left there are Channel icons and channel titles, and on right there is either an empty star or a full golden star. By clicking on an empty star, alice bookmarks that channel, and the star should turn to yellow and vice versa. when she clicks on a channel item or bookmarks it, she will be redirected to (3) DETAILED-CHANNEL.

(3)
DETAILED-CHANNEL:
She can view all the retrieved posts for the selected channel as well as the name of the channel's author. she also should be able to bookmark/unbookmark the channel here. alice can click on comment icon at bottom-right of each post to be redirected to (5) POST-DETAIL where she can put a comment on that post.

(4)
DETAILED-CHANNEL-LIST:
This is the combination of (2) and (3) for larger views and the description is the union of the two above.

(5)
POST-DETAIL:
It is very similar to (3), alice will see the channel info still fixed at top (with bookmark/unbookmark capability) then the selected post will follow, under which there is an input bar for writing a comment on that post. If alice writes something and hits enter the comment will be loaded at the end of the list of comments. alice can see other comments under the post. at the head of each comment, there is a link to its author. Alice can either click on that link to be redirected to the author's (7) PROFILE or click on comment icon in order to be redirected to (6) COMMENT-DETAIL.

(6)
COMMENT-DETAIL:
It is very similar to (5). Just substitute selected post with selected comment. The only difference here is that as each selection of a comment will lead to a new page and as url cannot grow unbounded, the back button in this page always redirect you to POST-DETAIL(5).

(7) PROFILE
If profile belongs to another user, alice will see a bookmark icon at top right of the cover. she can click on that icon in order to follow that user (the icon should turn into red). clicking again on that icon will cause unfollow. alice can see the list of bookmarked channels by that user under 'star' tab and the list of following users by that user under the 'human' icon. clicking on each item will redirect her to either the corresponding channel or user profile.

If it is alice's profile then she cannot see bookmark profile icon for her own! instead she should see an edit icon at top left of her cover which by clicking on it she will be redirected to profile-edit page. she can unbookmark any item in her list of bookmarked channels or users at the bottom of her profile by just clicking on the corresponding icons. unbookmarked channels/users should disappear from her list.





---
bob has role 'MODERATOR' or in code 'ADMIN'.
when bob signs-in, he has all the properties like alice except:
When he logs-in in the HOME under the page's header, he will see a button labeled as 'Admin Panel'. when he clicks on this, he will be redirected to (1) MODERATOR_HOME.

(1)
MODERATOR_HOME:
he can select either users or channels to continue. If he selects 'users' he will be redirected to (2) MODERATOR_USERS, and if 'channels', to (4) MODERATOR_CHANNEL.

(2) 
MODERATOR_USERS: 
he will see a list of users with a part of their information. he can click on the plus sign to create a new user. he has the ability to set the user as MODERATOR (admin in code). He can click on the username of the listed users at the first column to be redirected to their profile page (3) MODERATOR_PROFILE.

(3)
MODERATOR_PROFILE:
If he clicked on a non-moderator user, he will see two buttons at top-left of that user's cover. delete will remove that user and edit will open the edit page for that user, after delete or update operation he should be redirected to users list.

(4)
MODERATOR_CHANNEL:
he will see the list of all channels, if he clicks on one, he will be redirected to CHANNEL_DETAIL. This time he will see a 'Soft Delete' button at buttom-left of the channel header. if he clicks on that, the channel will be soft deleted. as explained above, we cannot create or update channels in TeleFeed.
