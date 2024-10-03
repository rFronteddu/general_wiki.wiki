## TCP Packet Control Bits
The control bits in the TCP packet header are used to control the status of the TCP connection and can indicate various control information such as connection establishment, termination, and reset.

There are six common control bits:
* **SYN** (Synchronize Sequence Numbers): Requests to establish a connection (part of the three-way handshake). It is set in the initial packet during connection establishment, indicating that the sender wishes to establish a connection and synchronize sequence numbers. Since TCP is bidirectional, both sides need to send a SYN when establishing a connection (note that it consume a sequence number even if there is no data being transmitted). 
* **ACK** (ACKnowledgment Field Significant): Acknowledges received Data. When the ACK flag is set, the receiver fills in the next expected sequence number in the ack field. An ACK packet that does not carry data does not consume a sequence number.
* **FIN** (No More Data From Sender): Requests to terminate the connection (part of the four-way wave-off). It is set in the packet after all data has been sent, notifying the receiver that the sender has finished sending all data. As TCP is bidirectional, both sides need to send a FIN when closing the connection. FIN do not carry data but do consume a sequence number.
* **RST** (Reset the Connection): Resets the connection, used for abnormal or erroneous connection termination. When the receiver receives the RST flag, it immediately terminates the connection without any data confirmation.
* **PSH** (Push Function): Indicates to the receiver that received data should be delivered to the application layer immediately, suggesting that the data should be processed quickly rather than waiting for more subsequent data.
* **URG** (Urgent Pointer Field Significant): Indicates that the data has high priority and should be processed by the receiver ASAP.
* **ECE** (ECN-Echo): Indicates whether both parties have negotiated support for Explicit Congestion Notification during the 3-way handshake.

## Sequence Number (Seq)
Since TCP is bidirectional, both sides of a single connection can send data to each other, so each side must maintain its own Seq field. The Seq is dynamically and randomly generated, which helps prevent forged packets from resetting the connection (RST attack).

TCP provides ordered transmission so each data segment must include a Seq number field:
* When the receiver gets out-of-order packets, it can reorder them based on the Seq.
* When the receiver gets duplicate packets, it can deduplicate them based on the Seq.

The Seq is derived by adding the Seq number and the length of the previous segment. Therefore, in the process of TCP data transmission, the segments sent by either party should be continuous: the Seq number of the next packet equals the Seq of the previous packet plus the length (except for the 3-way handshake and 4-way wave-off). It is important to note that the Len does not include the length of the TCP header.

## ACK (Acknowledgment Number)
The receiver tells the sender which segments (Seq numbers) it has received.

For example, if A sends a segment Seq:x Len:y to B, then B ACK response would be x + y, meaning it has received all bytes up to x + y. The ACK number the receiver sends back is equal to the next Seq number that the sender expects to send. Therefore, the ACK number of packet 10377 is equal to the Seq number of packet 10378. If neither party sends any data during communication, then the ACK number returned by the other party will not change.

## Classic TCP state machine 
![image](https://github.com/user-attachments/assets/f619c3cd-459e-413c-95df-ce070a8df7f3)

![image](https://github.com/user-attachments/assets/9c1e275e-b5ee-4b32-906f-c22fd36cbdd7)

## 3-Way Handshake
![image](https://github.com/user-attachments/assets/f256d6c4-89bd-4a93-b6d7-4571af1416bf)
![image](https://github.com/user-attachments/assets/87bf4611-2df3-4806-839d-e4b15535ca73)

Note that client and server perceive the completion of the connection at different times:
* the client after the second handshake
* the server after the third handshake

Without handshake, client and server don't know about each other. If we had one-way handshake, i.e. only the sender sends SYN to the receiver, the sender would not be able to confirm whether its transmission function work properly and the receiver cannot confirm whether its reception function works properly. With a two-way, the receiver cannot confirm whether its transmission function is working correctly and whether the sender's reception function is working correctly. If TCP had only two handshakes, an invalid (Expired duplicate) connection could be established on the server. What the 3-way handshake confirms is the initial sequence number of both the sender and receiver. This value distinguishes the current connection from historical old connections.


