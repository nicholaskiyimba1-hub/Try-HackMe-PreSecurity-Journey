# OSI Model

## Introduction

The Open Systems Interconnection (OSI) model is a conceptual framework used to describe how network communication can be divided into seven layers. It helps me understand the different functions involved when data moves between applications and devices. Real network protocols do not always fit perfectly into one OSI layer, but the model provides a useful way to discuss networking and troubleshoot communication.

## Encapsulation and Decapsulation

When data is sent across a network, each layer adds information needed by the corresponding layer on the receiving system. This process is called encapsulation. At the receiving end, the information added by the layers is interpreted and removed as the data moves upward through the stack. This reverse process is called decapsulation.

The names used for protocol data units differ by layer. Application data is commonly called data at the upper layers. The transport layer uses segments for TCP and datagrams for UDP. The network layer uses packets, the data-link layer uses frames, and the physical layer transmits bits.

## The Seven Layers

### Layer 7: Application

The application layer provides network services and protocols used by applications. Examples include HTTP for web communication, DNS for name resolution, and SMTP for email transfer. It is not the graphical interface itself; it defines application-level communication that software can use.

### Layer 6: Presentation

The presentation layer describes how data is represented so that communicating systems can interpret it. Its responsibilities can include data format translation, character encoding, serialization, and encryption or decryption. In practical TCP/IP networks, these functions are often handled by application protocols and libraries rather than by a separate layer.

### Layer 5: Session

The session layer concerns establishing, managing, synchronizing, and ending communication sessions between applications. It can provide mechanisms for dialog control and recovery points. Many modern protocols implement session-related functions within application protocols or other layers rather than as a distinct OSI layer.

### Layer 4: Transport

The transport layer provides communication between application processes on different hosts. TCP and UDP are two important transport protocols.

TCP is connection-oriented and provides an ordered, reliable byte stream. It uses acknowledgements, sequence numbers, retransmissions, and flow control to manage delivery. TCP does not guarantee that data will arrive if the connection fails; it provides mechanisms to detect and recover from many transmission problems while the connection remains usable.

UDP is connectionless and sends datagrams without establishing a TCP-style connection. It does not provide built-in delivery acknowledgements, retransmission, or ordering. Applications that use UDP may implement any reliability or ordering they require.

### Layer 3: Network

The network layer is responsible for logical addressing and forwarding packets between networks. IP operates at this layer. Routers examine network-layer information, including destination IP addresses, to decide where to forward packets.

Routing protocols such as OSPF and RIP help routers exchange information used to build routing tables. Routers are commonly described as Layer 3 devices because they make forwarding decisions using network-layer information.

### Layer 2: Data Link

The data-link layer provides communication over a local link. Ethernet and Wi-Fi use data-link functions to organize data into frames and deliver them across a local network segment. A frame can contain source and destination MAC addresses, along with other fields used by the relevant link technology.

Switches commonly forward Ethernet frames using their MAC address tables. The destination MAC address is relevant to delivery on the local link; it does not replace the destination IP address used for routing between networks.

### Layer 1: Physical

The physical layer concerns the transmission of raw bits over a physical or radio medium. It includes characteristics such as electrical or optical signalling, radio frequencies, connectors, cabling, and data rates. Examples include copper Ethernet cabling, fibre-optic links, and the radio transmission used by Wi-Fi.

## Why the OSI Model Matters

The OSI model gives me a structured way to describe where a networking function occurs and where a problem may exist. For example, a damaged cable is a physical-layer issue, a local Ethernet switching problem concerns the data-link layer, and an incorrect IP route concerns the network layer. An application protocol error is more likely to involve the application layer.

The layers are a learning and troubleshooting model, not a strict description of how every real protocol stack is implemented. The TCP/IP model groups some of these functions differently, and many protocols span or combine responsibilities that the OSI model separates.

## Conclusion

The main idea I took from this topic is that network communication involves several different functions, from application-level protocols down to the transmission of bits. Encapsulation adds the information needed at each layer, while decapsulation interprets that information at the receiving end. Understanding the seven layers helps me describe network communication more accurately and gives me a framework for troubleshooting.