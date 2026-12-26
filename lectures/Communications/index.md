# Communications

communication network provide data exchange between two or more endpoints

Networks can used switched,multicast and broadcast communications

**Switched network** is communication network which switching devices (Router-Switch) connecting multiple nodes each other and forward data from source to destination.

- Usual approach in wide-area networks

- Partially (instead of fully) connected

- Routing is the process of choosing the next segment.

## Circuit Switching v Packet Switching

**Circuit switching** is connection-oriented
- Establish a dedicated path between hosts
– Data can flow continuously over the connection

**Packet switching** Divides messages into fixed-size units (packets), which are routed through the network individually .

### Message Switching
Entire messages are transmitted from node to node

### Advantages of packet switching:

– Requires little or no state information– Failures in the network aren't as troublesome– Multiple messages share a single link
### Advantages of circuit switching

– Fast, once the circuit is established

---

Packet switching is the method of choice 
since it makes better use of bandwidth.

### Broadcast and Unicast
![Other technologies](images/broad-multi.png)

### LAN and WAN
 
- WANs (Wide Area Networks) cover a wider area, connect LANS
  
- LANs are faster and more reliable than WANs, but there is a limit to how many nodes can be connected, how far data can be transmitted

## Protocols
protocol is a set of rules that defines how two entities interact.

For example: HTTP, FTP, TCP/IP

Layered protocols have a hierarchical organization

### OSI
Divides issues into 7 levels, or layers, from most concrete to most abstract

Each layer provides an interface (set of operations) to the layer immediately above

Physical: standardizes electrical, mechanical, and signaling interfaces

Data Link: provides low-level error checking

Network: routing (generally based on IP)

Transport : provides actual communication facilities for most distributed systems

- TCP guarantees reliable transmission even if packets are lost or delayed.
- Packets must be acknowledged by the receiver if ACK not received in a certain time period, resend. 

Session layer: rarely supported

Presentation : also not generally used

Application : be a set  of basic services

### Middleware protocols

Middleware is the software layer that sits between the OS and distributed applications , enables communication, coordination, and data exchange across a distributed system.

- Protocols for remote procedure call (RPC- Sun RPC - gRPC)

- Protocols to support message-oriented services. (MQTT, AMQP, JMS, IBM MQ, RabbitMQ)

## Types of Communication

- Persistent vs. transient
- Synchronous vs. asynchronous
- Discrete vs. streaming

Persistent: messages are held by the middleware 
service until they can be delivered.  (Think 
email)

Sender can terminate after executing send– Receiver will get message next time it runs

Transient: Messages exist only while the sender and receiver are running– Communication errors or inactive receiver cause the message to be discarded.

Asynchronous: (non-blocking) sender resumes execution as soon as the message is passed to the communication/middleware software