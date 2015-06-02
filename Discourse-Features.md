A list of Discourse Features explained in greater detail.

# Likes

Express agreement, support, and highlight interesting posts with the prominent ❤ button on every post.

![Discourse Likes](http://erlend-sh.github.io/images/discourse-likes.png)

- All *likes* are public, visible in the liked post or a user's profile.
- *Liking* a post will trigger a notification to the post's author (default user setting).
- *Likes* can trigger [badges](#). Example: a post with 10 likes will grant the author a "Nice Post" badge (default admin setting).
- You can not *like* your own post.
- You can only *like* a post once.
- You can only undo a *like* within 10 minutes after submitting the *like*. (default admin setting).
- Likes affect [post rankings](#) (Top, external comments etc.)


# Badges

Badges in Discourse reinforce positive user behaviour and facilitates "learning by doing". It is a central part of Discourse's [gamification](http://blog.codinghorror.com/the-gamification/) features.

There are two ways to receive a badge:

1. Manually granted by an administrative user
2. Automatically granted by the system

Furthermore, all badges have some optional properties.

- Allow badge to be used as a title
- Can be granted multiple times
- Show badge on the public badges page
- Show post granting badge on badge page


### Creating Badges

Manual and automatic badges are [created the same way](#admin). What sets them apart is how they're triggered.

### Manual Badges

A badge can only be granted by an administrative user. See [how to manually grant a badge](#admin).

### Automatic Badges

Automatic badges are granted by special triggers. Discourse comes with a lot of default badges out of the box, but administrative users can also create custom ones. At their most basic, automatic badges are simple "kudos!" for users who are just starting out.

For example:

- Added a link
- Received a like.

Certain badges also coincide with new [trust levels](#). When you've attained a new trust level, you'll receive a corresponding badge to notify you of the bump-up.

- Trust Level 1 --> Basic
- Trust Level 2 --> Member
- Trust Level 3 --> Regular
- Trust Level 4 --> Leader

Want to create your own automatic badge? Go read [how to make an automatically granted badge]().

### Badge Types - WIP

Bronze/Silver/Gold *What do they actually mean?*

## Further Reading

- Browse all articles with the Badges tag
- Trigger custom badge queries
- Other stuff

# Wiki Posts

A wiki post is a special type of post that can be edited by any user on your forum.

To [mark a post as wiki-editable], you need moderator/admin privileges.

[pic]

#### Wiki Post Properties

- Post will be highlighted (default is green)
- Takes advantage of Discourse's built in [revisions](#).
- Post can be edited by any user with TL1(?) or above.
- Simultaneous editing is not supported. The latest save becomes the latest revision.