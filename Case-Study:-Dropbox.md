# Dropbox Clone
We want to design a file hosting service like Dropbox or Google Drive.

## Requirements and goals of the system
1. Users can upload and download their files/photos from any device
2. users can share files or folders with other users
3. Automatic sync between devices, updates should be reflected
4. Storing file up to a GB
5. ACID should be guaranteed for all operations
6. Offline editing, user can add/delete/modify offline and changes should be reflected when they come back online.
7. Snapshotting data to retrieve older versions

## Design considerations
* Expect high read and write volume, roughly same ration
* We can store files in smaller chunks (say 4MB) to improve performance in case of failure (retrieve only missing chunks when operation fails)
* We can reduce data exchange by transferring updated chinks only
* By removing duplicate chunks we can save storage space and bw usage
* keeping a local copy of the metadata (file name, size, etc) with the client can save round trip trips to the server.
* For small changes, client can just upload the diffs

## Capacity Estimation and Constraints
* Assume 500M users, and 100M daily active users (DAU)
* Assume on avg, each user connects from three devices (pc, tablet, phone)
* Assume an user has 200 files photo => 100 billion files,
* assume avg file size 100KB -> 100B * 100KB = 10Peta Bytes
* Finally assume 1M active connections per minute

## High Level Design
The user will specify a folder as the workspace on their device. Any file/photo/folder in this folder will be uploaded to the cloud, when a file is modified or deleted, it will be reflected in the same way in the cloud storage.

The user can specify similar workspaces on all their devices and modifications are propagated between same workspaces in different devices.

At a high level, we need to store files and their metadata like file name, file size, directory, etc. and who this file is shared with.

We need server for files and servers for metadata. We also need a mechanism to notify clients whenever updates happen so they can synchronize.

![High Level Dropbox Clone](https://github.com/rFronteddu/general_wiki/blob/main/img/4/dropbox-hl-1.png)


