# Messenger Clone
## Requirements and goals
### Functional requirements
1. one-on-one convs between users
2. keep track of online/offline status of users
3. store chat history

### Non-functional requirements:
1. Real-time chat with minimal latency
2. Highly consistent, same history in all-devices
3. Highly available, can be scarified for consistency.

### Extra
* Support group chat
* Notify users of new messages when they are offline

## Capacity estimation and constrains
* Assume 500M daily active users
* Assume on avg, each user sends 40 message daily
* => 20B messages per day.

### Storage estimation
* Assume each msg is 100bytes, to store all the messages we need 20B * 100bytes = 2TB/day
* To store five years we need 2TB * 365 DAYS * 5 YEARS ~ 3.6PB
* We also need to store user info and message metadata (ID, Timestamp) but the above calculation does not take into consideration data compression and replication.

### Bandwidth Estimation
* With 2TB of data every day, we have 25MB of incoming data (2TB / 86400 sec)
* Each message has to go to at least another user so we will have 25MB/s outgoing too

## High Level Design
We will have a chat server that will orchestrate comms between users. When a user want sto send a message, they will connect to the chat server and send the message to the server. The server then will pass the message to other users and store it in in a DB. The server sends acknowledgments to sources when messages are received by the server and when they are delivered to destinations. The clients send acknowledgments to servers each time they receive a message.

![HL Design](https://github.com/rFronteddu/general_wiki/blob/main/img/5/hl-1.png)

## Detailed Component Design
### Message Handling
#### We need to decide how to efficiently send/receive data
To send a message, a user needs to connect to a server and post a message for the other users. To get a message from the server a user can either periodically pull or keep an open connection that the server uses to notify the client of new messages. Pull is not scalable because it causes traffic even if there is nothing being exchanged between users. We would also have to pull frequently to minimize latency. We then prefer a push model that has the server maintaining a connection with each client.

#### How to maintain an open connection with the server
We can use LongPolling or WebSocket. WebSocket is faster and uses fewer resources so we prefer it in this case.

#### How to keep track of opened connection to redirect messages to use efficiently?
Server maintains a hash table, the key is the userID and the value is the connection object. Whenever a server receives a message for a user, it looks up that user in the table to find the connection and send the message.

#### What to do when a server receives a message for a user that is offline?
If the receiver disconnects, the server can notify the sender about the delivery failure. We can embed the retry logic in the client so that user's don't have to retype message or store the message in the server and retry sending once the receiver reconnects.

#### How many chat servers we need?
If we plan for 500 M connections at any time, and assuming modern server can handle 50K concurrent connections at any time we would need at least 10K servers.

#### How do we know which server holds the connection to which user?
We can use a software load balancer in front of our chat servers that map each UserID to a server to redirect requests.

#### How does a server process a "deliver message" request
Upon receiving a message
* Server stores the message to the db first to avoid loss (we don't need to wait for this to complete)
* send message to receiver (find server that holds connection with receiver and pass message to it)
* ack message to sender

#### How do we maintain sequencing of messages?



