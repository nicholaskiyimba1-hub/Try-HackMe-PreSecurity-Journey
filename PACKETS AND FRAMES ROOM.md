# Packets and Frames

## Introduction

Packets and frames are units of data used at different layers of network communication. Applications generate data, transport protocols organize it for communication between processes, IP packages it for delivery between hosts, and link-layer protocols place it into frames for transmission across a local network link.

A packet is not simply a frame placed inside another packet. More precisely, an IP packet is carried inside a data-link frame on a particular network link. As data moves through the network stack, each layer adds its own header and, in some cases, a trailer. This process is called encapsulation. The receiving system performs decapsulation to interpret and remove the protocol information.

## IP Packets

An IPv4 packet header contains fields that help routers and receiving systems handle the packet. Important fields include the source IP address, destination IP address, and Time to Live (TTL). The TTL is reduced by routers as the packet is forwarded. When it reaches zero, the packet is discarded to prevent it from circulating indefinitely.

The IPv4 header also includes a header checksum, which checks the IPv4 header for corruption. It does not provide a checksum for the entire packet payload. TCP and UDP have their own checksum mechanisms for their respective segments or datagrams. A checksum can help detect accidental corruption, but it is not a cryptographic integrity mechanism and does not protect against deliberate modification.

The source IP address identifies the sending host at the IP layer, while the destination IP address identifies the intended destination. Routers use the destination IP address to make forwarding decisions. The source address is not simply an address that tells the packet where to return; it is part of the packet's addressing information and can be affected by mechanisms such as Network Address Translation.

## Ethernet Frames

A frame is a data unit at the data-link layer. In an Ethernet frame, the header includes source and destination MAC addresses, and the frame also contains a type or length field. A Frame Check Sequence (FCS) at the end of the frame is used for error detection on the Ethernet link.

The destination MAC address is used to deliver the frame on the local network segment. If a host needs to send an IP packet to a destination on another network, it normally sends the frame to the MAC address of its default gateway. The router then forwards the IP packet using a new frame on the next link. The link-layer addresses can therefore change at each routed hop, while the source and destination IP addresses generally remain the same unless a network function such as NAT modifies them.

## TCP/IP Model

The TCP/IP model is commonly described using four layers: application, transport, internet, and network access. It is a practical model for the protocol suite used on the Internet.

The application layer includes protocols such as HTTP, DNS, and SMTP. The transport layer includes TCP and UDP. The internet layer includes IP and related protocols used for addressing and routing. The network access layer covers the local-link and physical transmission functions needed to move data over the current network.

As data travels down the stack, each layer encapsulates the data from the layer above. At the destination, the receiving system decapsulates it as the data moves upward.

## TCP and the Three-Way Handshake

TCP is a connection-oriented transport protocol. Before normal data transfer begins, the two endpoints usually establish a connection using a three-way handshake. This exchange synchronizes initial sequence numbers and confirms that both endpoints can communicate.

The first message is a SYN segment sent by the client to request a connection and provide its initial sequence number. The server responds with a SYN-ACK segment, acknowledging the client's SYN and providing its own initial sequence number. The client then sends an ACK segment acknowledging the server's SYN. After this exchange, the TCP connection is established and application data can be transferred.

TCP uses sequence numbers to identify byte positions in the stream and acknowledgements to indicate the next byte expected. An ACK is not simply confirmation that an entire series of packets has been received; it acknowledges data up to a particular point in the byte stream. TCP can retransmit data when acknowledgements are not received as expected.

TCP uses flags for connection management. SYN is used during connection establishment. FIN is used to close a connection gracefully when an endpoint has finished sending data. RST is used to reset a connection abruptly. TCP does not use a separate generic DATA flag to identify ordinary application data; data is carried in TCP segments alongside the relevant control flags.

## Ports

A port number identifies a transport-layer endpoint associated with an application or service on a host. TCP and UDP each have a 16-bit port-number space, from 0 through 65535. The commonly used port ranges are system ports from 0 through 1023, user or registered ports from 1024 through 49151, and dynamic or private ports from 49152 through 65535. Port assignments are conventions and do not prove which service is actually running on a particular port.

Some common examples include FTP control on TCP port 21, SSH on TCP port 22, HTTP commonly on TCP port 80, HTTPS commonly on TCP port 443, SMB on TCP port 445, and Remote Desktop Protocol commonly on TCP port 3389. Modern HTTP/3 uses QUIC over UDP, normally on port 443. The service and transport protocol should both be considered when interpreting a port.

## What I Learned

The important distinction is that packets and frames belong to different layers and have different addressing roles. IP addresses support communication between hosts across networks, while MAC addresses support delivery over a local link. TCP provides a reliable, ordered byte stream using sequence numbers, acknowledgements, and retransmissions, while UDP provides datagram transport without those built-in reliability features.

Understanding encapsulation, IP packet fields, Ethernet frame addressing, TCP connection establishment, and port numbers gives me a clearer picture of how data moves from an application on one host to an application on another.