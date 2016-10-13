Welcome to the CECS327 wiki!

Notes:

# 9/8/2016

## UDP features
* It has a short header that includes the source and destination port numbers, a length field and a checksum
* UDP offers no guarantee of delivery
* Provides a means of transmitting messages of to to 64 kbytes in size

## TCP features
* Provides reliable delivery of arbitrarily long sequences of bytes via stream-based programming abstraction
* is connection oriented
* sequencing
* flow control
* retransmission

### Characteristics of interprocess communication
* to communicate, one process sends a message to a destination and another process at the destination receives the message
* A queue is associated with each message destination
* Sending processes cause messages to be added to remote queues
* receiving processes remove messages from local queues
* Communication between the sending and receiving processes may be either synchronous (blocking) or asynchronous(non-blocking)
* The receive operation can have blocking and non-blocking variants

[OSI Layers](https://bbcsulb.desire2learn.com/d2l/lp/documents/aFUJ2NrbfQIKr1ywTwKH3686283/12/4)


### UDP datagram communication

* Datagram sent by UDP is transmitted from a sending process to a receiving process without acknowledgement or retries
* If a failure occurs, the message may not arrive
* To send or receive messages a process must first create a socket bound to an Internet address of the local host and a local port.
* Server will bind its socket to a known server port
* A client binds its socket to any free local port.
* The receive method returns the Internet address and port of the sender, in addition to the message, allowing the recipient to send a reply.

* Message size: The receiving process needs to specify an array of bytes of a particular size in which to receive a message
* Blocking: Sockets normally provide non-blocking sends and blocking receives for datagram communication
* The send operation returns when it has handed the message to the underlying UDP and IP protocols
* On arrival, the message is placed in a queue for the socket that is bound to the destination port.
* The message can be collected from the queue by an outstanding or future invocation of receive on that socket.
* Messages are discarded at the destination if no process already has a socket bound to the destination port

### Synchronous Distributed Systems
a synchronous distributed system to be one in which the following bounds are defined:
* The time to execute each step of a process has known lower and upper bounds.
* Each message transmitted over a channel is received within a known bounded time
* Each process has a local clock whose drift rate from real time has a known bound

### Asynchronous Distributed Systems
Many distributed systems, such as the Internet, are very useful without being able to qualify as synchronous systems. Therefore we need an alternative model. An asynchronous distributed system is one in which there are no bounds on:
* Process execution speeds — for example, one process step may take only a picosecond and another century; all that can be said is that each step may take an arbitrary long time.
* Message transmission delays — for example, one message from process A to process B may be delivered in negligible time and another may take several years. In other words, a message may be received after an arbitrarily long time.
* Clock drift rates — again, the drift rate oa clock is arbitrary.
The asynchronous model allows no assumptions about the time intervals involved in any execution.  

### UDP client sends a message to the server and gets a reply

```
import java.net.*;
import java.io.*;

public class UDPClient {
  public static void main(String args[]) {
    // args give message contents and server hostname
    DatagramSocket aSocket = null;
    try {
      aSocket = new DatagramSocket();
      byte [] m = args[0].getBytes();
      InetAddress aHost = InetAddress.getByName(args[1]);
      int serverPort = 6789;
      DatagramPacket request = new DatagramPacket(m, m.length(), aHost, serverPort);
      aSocket.send(request);
      byte[] buffer = new byte[1000];
      DatagramPacket reply = new DatagramPacket(buffer, buffer.length);
      aSocket.receive(reply);
      System.out.println("Reply: " + new String(reply.getData()));
    } 
    catch (SocketException e) { 
      System.out.println("Socket: " + e.getMessage());
    } 
    catch (IOException e){
      System.out.println("IO: " + e.getMessage());
    }
  } finally {
    if(aSocket != null) {
      aSocket.close();
    }
  }
}
```
```
import java.net.*;
import java.io.*;
public class UDPServer {
  public static void main(String args[]) { 
    DatagramSocket aSocket = null;
    try {
      aSocket = new DatagramSocket(6789);
      byte[] buffer = new byte[1000];
      while(true) {
        DatagramPacket request = new DatagramPacket(buffer, buffer.length);
        aSocket.receive(request);
        DatagramPacket reply = new DatagramPacket(request.getData(),
        request.getLength(), request.getAddress(), request.getPort());
        aSocket.send(reply);
      }
    } catch (SocketException e) {
      System.out.println("Socket: " + e.getMessage());
    } catch (IOException e) {
      System.out.println("IO: " + e.getMessage());
    }
  } finally {
    if(aSocket != null) {
      aSocket.close();
    } 
  }
}
```

### TCP stream communication

* Message sizes: TCP stream decides how much data to collect before transmitting it as one or more IP packets
* Lost messages: The TCP protocol uses an acknowledgement scheme.
* Flow control: The TCP protocol attempts to match the speeds of the processes that read from and write to a stream
* Message duplication and ordering. Message identifiers are associated with each IP packet,
* Message destinations. A pair of communicating processes establish a connection before they can communicate over a stream
* Establishing a connection involves a connect from client followed by an accept from server
* The listening socket maintains a queue of incoming connection requests.
* In the socket model, when the server accepts a connection, a new stream socket is created for the server to communicate with a client, meanwhile retaining its socket at the server port for listening for connect requests from other clients.
* Each socket has an input stream and an output stream
* When an application closes a socket, this indicates that it will not write any more data to its output stream
* When a process exits or fails, all of its sockets are eventually closed and any process attempting to communicate with it will discover that its connection has been broken
* Failure model: TCP streams use checksums to detect and reject corrupt packets and sequence numbers to detect and reject duplicate packets. For the sake of the validity property, TCP streams use timeouts and retransmissions to deal with lost packets. TCP may declare a broken connection if packet loss passes a limit
* Use of TCP: HTTP, FTP, Telnet, SMTP

### Message Ques
* Message queues provide a point-to-point service using the concept of a message queue as an indirection
* The main use of such products is to achieve Enterprise Application Integration
* They are also extensively used as the basis for commercial transaction processing systems


###Chapter 1: Characterization of Distributed Systems

* Characteristics
* Concurrency
* No global clock
* Independent failures
* Motivation
* Share resources
* Examples
* Challenges
* Heterogeneity, Openness, Security, Scalability, Failure handling, Concurrency, Transparency


###Chapter 2: Architectural Models

* 4 questions to understand the fundamental building blocks of a distributed system
* What are the entities that are communicating in the distributed system?
* What communication paradigm is used?
* What roles and responsibilities do they have in the overall architecture?
* How are they mapped on to the physical distributed infrastructure?
* Architectural patterns


###Chapter 2: Fundamental models

* Communication performance characteristics:
* Latency, bandwidth, Jitter
* Computer clocks and timing events
* Synchronous and Asynchronous distributed systems
* Failure Model
* Fail-Stop
* Crash
* Omission
* Send and Receive Omission
* Arbitrary failures

###Chapter 3: Networking and Internetworking

* Network performance:
* Latency
* Data transfer rate
* Message transmission time
* The system bandwidth or throughput
* Types of network (WAN, LAN, MAN, PAN, …)
* Messages and Packets
* Protocol layers
* OSI model
* TCP/IP
* Routing


###Chapter 3: Internetworks

* Routers, Bridges, Hubs, Switches, Tunneling
* Internet Protocols
* TCP
* UDP (User Datagram Protocol)
* IP version 6


###Chapter 4: Interprocess Communication

* The characteristics of interprocess communication
* Sockets and ports
* UDP datagram communication
* TCP stream communication
* External data representation and marshalling
* Extensible Markup Language (XML)
* Multicast communication
* Network virtualization: Overlay networks


###Chapter 5: Remote invocation

* Request-reply communication
* RPC exchange protocols
* Design issues for RPC
* The object model and distributed object model
* Java RMI


###Chapter 6: Indirect Communication

* Indirect communication
* Space uncoupling
* Time uncoupling
* Group communication
* Publish-subscribe systems
* Message queues
* Shared memory approaches
* Tuple space communication


###Chapter 7: Operating System support

* Operative Systems
* The operating system layer
* Kernels
* Processes and threads
* Address space
* Invocation performance
* Asynchronous operation
* Monolithic kernel and microkernel
* Virtualization at the operating system level


### Routing Overlay
* Simple interface
* locate objects
* add and remove objects 
* scalable
* Load Balancing
* Anonymity, security 