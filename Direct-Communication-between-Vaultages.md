# Direct Communication between Vaultages

There are several options to implement direct communication between Vaultages in Java:

1. Java Socket
   1. Java Socket (https://docs.oracle.com/javase/tutorial/networking/sockets/index.html)
   2. Apache MINA (https://mina.apache.org/)
2. Peer-to-peer (P2P) 
   1. JXSE/JXTA (https://en.wikipedia.org/wiki/JXTA)
   2. TomP2P (https://github.com/tomp2p/TomP2P)
   3. Hive2Hive (https://github.com/Hive2Hive/Hive2Hive)

## Java Socket

The simplest implementation is to use Java socket. Both communicating vaultages can act as a server and client. This approach can be implemented directly in a local network. However, the challenge is when we want to make it work over the internet. Some extra efforts need be done to configure networks (NAT, port forwarding, routing, firewall, etc.) particularly in the case where both vaultages are in different (private) networks. 

Apache MINA is a network application framework which helps users develop high performance and high scalability network applications easily. We could use this advance framework to the approach mentioned above (vaultages act as a server and client) but still efforts to configure networks still need to be done.

We could also use **[Hole punching](https://en.wikipedia.org/wiki/Hole_punching_(networking))** technique to establish connections between these vaultages, which mean each client connects to an unrestricted third-party server (can ActiveMQ do this?) that temporarily stores external and internal address and port information for each vaultage. 

## Peer-to-peer (P2P) 

I found not many mature P2P libraries for Java. **JXSE/JXTA** has been **abandoned** by Oracle, and **the last version** (2.7) was released in **March 2011**. This library was quite popular. I found many books and online articles that talk about it prior to 2013. JXTA protocols are defined as a set of XML messages which allow any device connected to a network to exchange messages and collaborate independently of the underlying network topology. JXSE is its Java implementation.

**TomP2P** is a P2P library and a *distributed hash table* (DHT) implementation which provides a decentralized key-value infrastructure for distributed applications. Each peer has a table that can be configured either to be disk-based or memory-based to store its values. It supports direct messages between peers (https://tomp2p.net/doc/M05-1up_v2.pdf, page 5, https://tomp2p.net/doc/advanced/).

**Hive2Hive** is  an open-source library, written in Java, for secure, distributed,  P2P-based file synchronization and sharing. It is built on top of TomP2P an advanced, high-performance DHT (distributed hash table) for multi-key-value pairs. This could be **an alternative** to **Syncthing** if we want to go for Java-based synchronisation.

## Conclusions

First, implementing a solution using Java socket is the simplest one. Let's see if we could use ActiveMQ as the third-party server for hole punching. Also, TomP2P's support to direct messaging is also important to be explored. 