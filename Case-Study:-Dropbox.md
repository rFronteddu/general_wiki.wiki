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

## Cpacity Estimation and Constraints
