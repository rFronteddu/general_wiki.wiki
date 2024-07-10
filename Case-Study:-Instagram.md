# Instagram Clone
Simpler version of IG, where a user can share photos and can also follow other users. The "News Feed" for each user will consist of top photos of all the people the user follows.

## Requirements and Goals of The System
### Functional Requirements
* Users should be able to upload/download/view photos
* Users can perform searches based on photo/video titles.
* Users can follow other users
* The system should be able to generate and display a user's News Feed consisting of top photos from all the people the user follows.

### Non Functional Requirements
* Highly Available
* Max 200ms latency for news feed generation
* Consistency can take a hit in the interest of availability, if a user doesn't see a photo for a while, it is ok
* Highly reliable, any uploaded photo or video should never be lost

## Design Considerations
* Read heavy for photos
  * Need efficient storage
  * Low latency is expected when viewing photo
  * Never lose photos after being uploaded

## Capacity Estimation
* Assume 500M total users, with 1M daily active users.  
* 2M new photos every day => 23 new photos every second
* Average photo file size => 200KB
  * Total space required for 1 day of photos: 2M (pics) * 200KB (avg pic size) => 400GB
  * 10 years: 400 * 365 (Days) * 10 (years) ~= 1425 TB

## High level system design
We need to support two scenarios, one to upload photos and one to view/search photos. We need an object storage to store the photos and a db for metadata about the photos.

![High Level Design](https://github.com/rFronteddu/general_wiki/blob/main/img/3/hl.png)

## Database Schema
We need to store data about users, their uploaded photos, and people they follow.

```
Photo
PK - PhotoID: int
     PhotoPath: varchar(256)
     PhotoLat: int
     PhotoLon: int
     UserLat: int
     UserLon: int 
     CreationDate: datetime
```

```
User
PK - UserID: int
     Name: varchar(20)
     email: varchar(32)
     DateOfBirth: datetime
     CreationDate: datetime
     LastLogin: datetime
     UserLon: int 
     CreationDate: datetime
```

```
UserFollow
PK - UserID1: int
PK - UserID2: int
```

SQL would be straightforward but scaling could be an issue. We can instead use a distributed key-value store enjoy the benefits offered by NoSQL. We can store pictures in S3.

We need to store relationship between users and photos and the list of people a user follows. We can use a wide-column datastore like Cassandra. For the UserPhoto table, the key would be UserID and the value would be the list of PhotoIDs the user owns, stored in different columns. Similarly for UserFollow table.

Key-value stores in general, always maintain a certain number of replicas to offer reliability. In these stores deleting don't get applied instantly, data is retained for certain days to support undeleting.

## Data Size Estimation
Let's estimate how much data will be going into each table and how much total storage we will need for 10 years.

### User
Assuming each int and datetime is four bytes, each row in the user's table will be of 68 bytes. If we have 500M users, we will need ~32GB

### Photo
With the same assumptions, each row will be 284 bytes. If 2M photos are uploaded every day, we will need ~0.5GB of storage per day. For 10 years we will need ~1.88TB

### UserFollow
Each row in UserFollow table will consist of 8 bytes. If we have 500M users that on average follow 500 users, we would need 1.82TB of storage for the UserFollow table.

### Total
In total we would need 32GB + 1.88TB + 1.82 TB ~= 3.7TB

## Component Design
Photo uploads can be slow as they have to go to disk whereas reads will be faster, especially when served from cache.

Uploading users can consume all the available connections, as uploading is a slow process. This means that reads cannot be served if the system gets busy with all the write requests. We should keep in mind that servers have a connection limit and leave space for reads. 

Assume a connection limit of 500 at any time (no more tan 500 concurrent uploads or reads). To handle this bottleneck, split reads and writes into separate services.

![High Level Design](https://github.com/rFronteddu/general_wiki/blob/main/img/3/dl1.png)

## Reliability And Redundancy
Losing files is not an option for our service, therefore, we will store multiple copies of each file so that if one storage server dies we can retrieve the photo from another.

The same principle applies to other components of the system. If we want high availability we need to have multiple replicas of services running in the system so that if a few services die we have other available. 