## TCP Packet Control Bits
The control bits in the TCP packet header are used to control the status of the TCP connection and can indicate various control information such as connection establishment, termination, and reset.

There are six common control bits:
* **SYN** (Synchronize Sequence Numbers): Requests to establish a connection (part of the three-way handshake). It is set in the initial packet during connection establishment, indicating that the sender wishes to establish a connection and synchronize sequence numbers. Since TCP is bidirectional, both sides need to send a SYN when establishing a connection. 
* **ACK** (ACKnowledgment Field Significant):