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

If we have 28B views per day, assume we must show every picture but that a user will likely only watch a video every 3, the total egress will be: 
* 28B * 280 / 86400 seconds for text => 93MB sec
* 28B/ 5 * 200KB / 86400 seconds for photos => 13GB sec
* 28B / 10 / 3 * 2MB / 86400s of video => 22 GB
* Total ~ 35 GB sec

## System API
We can have a REST API to expose the functionality of our service. 

### Add tweet
URL: /api/tweet
Method: PUT

Parameters
* api_dev_key (string, required):
  * Description: The API developer key of a registered account.
  * Purpose: Used to throttle users based on their allocated quota.
* tweet_data (string, required):
  * Description: The text of the tweet.
  * Constraints: Typically up to 140 characters.
* tweet_location (string, optional):
  * Description: The location (longitude, latitude) this Tweet refers to.
* user_location (string, optional):
  * Description: The location (longitude, latitude) of the user adding the tweet.
* media_ids (number[], optional):
  * Description: List of media IDs to be associated with the Tweet.
  * Note: All the media (photo, video, etc.) need to be uploaded separately.
Returns:
  * A successful post will return the URL to access that tweet. Otherwise, an appropriate HTTP error.

Request example: 
```
{
  "api_dev_key": "example_key",
  "tweet_data": "This is a new tweet!",
  "tweet_location": "40.7128,-74.0060",
  "user_location": "40.7128,-74.0060",
  "media_ids": [12345, 67890]
}
```

Response example: 
```
Success (200 OK)
{
  "url": "https://api.example.com/tweet/1234567890"
}
```

Wrong REQUEST
```
Error(400 BAD REQUEST)
{
  "error": "api_dev_key and tweet_data are required."
}
```

Wrong API_DEV_KEY
```
Error(401 UNAUTHORIZED)
{
  "error": "Invalid api_dev_key."
}
```

## High Level System Design
![HL](https://github.com/rFronteddu/general_wiki/blob/main/img/6/HL-1.png)

* We need to store 100M/86500 = 1150 tweets per second and read 28 billions / 86400 = 325K tweets per second. This looks like a read heavy system.
* We need multiple application servers to serve all these requests with load balancers in front of them for traffic distributions. 
* We need an efficient DB that can store all the new tweets and that can support a huge number of reads. 
* We need some file storage for photos and videos

On avg, the system will receive around 1160 new tweets and 325K read requests per second. This traffic will be distributed unevenly through the day, we should keep this in mind while designing the architecture of our system.

## DB Schema 
We need to store data about users, their tweets, their favorite tweets, and people they follow.

### Tweet
```
PK TweetID: Int
   UserID: int
   Content: varchar(140)
   TweetLat: int
   TweetLon: int
   UserLat: int
   UserLon: int
   CreationDate: datetime
   NumFavorites: int
```

### User
```
PK UserID: int
   Name: varchar(20)
   Email: varchar(32)
   DOB: datetime
   CreationDate: datetime
   LastLogin: datetime
```

### UserFollow
```
PK UserID1: int
PK UserID2: int
```

### Favorite
```
PK TweetID: int
PK UserID: int
   CreationDate: datetime
```

We can use the same consideration we used on instagram to figure out which db to pick.

## Data Sharding