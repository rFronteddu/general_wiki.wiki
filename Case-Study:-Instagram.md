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