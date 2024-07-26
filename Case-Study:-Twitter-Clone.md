# Twitter Clone
## Requirements
### Functional
* Users post new tweets
* Users follows other users
* Users can mark tweets as favorites
* Display timeline of top tweets from all the people the user follows
* Tweets can contain photos and videos

### Non-functional
* Highly available
* 200ms for timeline generation
* Consistency can be lax, it's ok if it takes a while for a user to see a new tweet

### Extended
* Search for tweets
* Reply to a tweet
* Hot topics
* Tag other users
* Tweet notification
* Who to follow? Suggestions
* Moments

## Capacity Estimation
* Assume 1 billion users with 200 million daily active users.
* Assume 100M new tweets daily 
* Assume each user follows 200 people on avg

### How many favorites per day?
If on avg, each user favorites five tweets per day: 200M * 5 fav = 1 billion favs

### Total tweet-views?
If on avg a user visit their timeline two times a day and visits five other people's pages:
* 200M * ((2 * 5) * 20 tweets) = 40 billion per day

### Storage Estimates
If each tweet has 140 characters and we need 2 bytes per character without compression. Let's add 30 bytes of metadata (ID, timestamp, userID, etc), the total storage becomes:
* 100M * (140 * 3 + 30) - 30GB per day
* In five years => 30GB * 365 * 5
* We also need to account for user's data, follows, favorites etc.

Finally, consider that a fifth of tweet has a photo and 1/10 a video. Assume that a photo uses 200KB on avg
and a video 2MB. This will lead to:
* 100M / 5 photo * 200KB + 100M/10 videos * 2MB ~ 24TB per day

### Bandwidth Estimate
Total ingress is 24TB per day, this translates to 290MB per second.

If we have 28B views per day, 