# Direct Messaging

Every vault should be able to have these roles, as a server and a client, to support direct messaging between vaults. ‘Server’ means a vault can receive a request from another vault and returns a response to the requester. ‘Client’ means a vault should be able to send to a request to another vault and receive a response when it’s expected. The ‘direct’ in the direct messaging denotes that the communication between a server and a client should be done without any brokers. Currently, the implementation of Vaultage makes use of **Apache ActiveMQ** as the broker that established communication between vaults. We opted for this strategy to bypass network barriers, such as two communicating vaults reside in different networks, are protected by firewalls, etc.

There are several ways to implements the ‘Server and Client’ in Java [1]: (1) Java Blocking IO using **Java Sockets**, (2) **Java NIO**, and (3) using frameworks built on top of NIO (e.g., **Netty** [2], **Apache MINA** [3], etc.). By looking at the list of its adopters, Netty seems to be an appropriate choice since it’s a proven solution [4].  However, it’s nice to have an interface where we could have different implementations for direct messaging. Thus, I have created two interfaces ***DirectMessageServer*** [5] and ***DirectMessageClient***, and develop two implementations. The first one is using Java Blocking IO, that is managing requests and responses using Java sockets in different threads (***SocketDirectMessageClient*** and ***SocketDirectMessageServer*** classes [7]). The second one is using Netty (***NettyDirectMessageClient*** and ***NettyDirectMessageServer*** classes [7]).

The direct message server can be started by either supplying an IP and port [8] through a vault’s constructor or calling ***startServer*** method [9], and it can be turned off using the ***shutdownServer*** method [10]. The IP and port should be open and accessible (public) to other vaults as they are intended for communication with other vaults. A vault has a map, ***publicKeyToRemoteAddress***, that maps a public key to its public network address (IP and port) [11]. This can be added manually [12], or through a broker [13]. The latter means every received message now contains the public address of the sender. The address is then saved into the map.

Every time a vault wants to message another vault. It seeks the public network address of the other vault using its public key. If the public key has a public network address, the vault tries to establish a direct connection with the other vault using the public network address. If the communication is successfully established, the vault then can send a message. Lastly, if the vault cannot create a direct connection, it then tries to send the message through a broker [14].

[1]. https://dzone.com/articles/java-io-and-nio

[2]. https://netty.io/

[3]. https://mina.apache.org/

[4]. https://netty.io/wiki/adopters.html

[5]. https://github.com/York-and-Maastricht-Data-Science-Group/vaultage/blob/4a449f85d568e248e67ca6b0f3ad1517705b4500/org.vaultage.core/src/org/vaultage/core/DirectMessageServer.java#L11

[6]. https://github.com/York-and-Maastricht-Data-Science-Group/vaultage/blob/4a449f85d568e248e67ca6b0f3ad1517705b4500/org.vaultage.core/src/org/vaultage/core/DirectMessageClient.java#L12

[7]. https://github.com/York-and-Maastricht-Data-Science-Group/vaultage/tree/master/org.vaultage.core/src/org/vaultage/core

[8]. https://github.com/York-and-Maastricht-Data-Science-Group/vaultage/blob/4a449f85d568e248e67ca6b0f3ad1517705b4500/org.vaultage.demo.fairnet/src/org/vaultage/demo/fairnet/FairnetVault.java#L28

[9]. https://github.com/York-and-Maastricht-Data-Science-Group/vaultage/blob/4a449f85d568e248e67ca6b0f3ad1517705b4500/org.vaultage.generator/generator/VaultBase.egl#L167

[10]. https://github.com/York-and-Maastricht-Data-Science-Group/vaultage/blob/4a449f85d568e248e67ca6b0f3ad1517705b4500/org.vaultage.generator/generator/VaultBase.egl#L177

[11]. https://github.com/York-and-Maastricht-Data-Science-Group/vaultage/blob/4a449f85d568e248e67ca6b0f3ad1517705b4500/org.vaultage.core/src/org/vaultage/core/Vaultage.java#L70

[12]. https://github.com/York-and-Maastricht-Data-Science-Group/vaultage/blob/4a449f85d568e248e67ca6b0f3ad1517705b4500/org.vaultage.demo.pollen/src/org/vaultage/demo/pollen/test/PollenTest.java#L122-L130

[13]. https://github.com/York-and-Maastricht-Data-Science-Group/vaultage/blob/4a449f85d568e248e67ca6b0f3ad1517705b4500/org.vaultage.core/src/org/vaultage/core/Vaultage.java#L405-L407

[14]. https://github.com/York-and-Maastricht-Data-Science-Group/vaultage/blob/4a449f85d568e248e67ca6b0f3ad1517705b4500/org.vaultage.core/src/org/vaultage/core/Vaultage.java#L299-L348