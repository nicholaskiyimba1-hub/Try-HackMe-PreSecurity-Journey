# Extending Your Network

## Port Forwarding

Port forwarding is a network configuration that directs traffic arriving at a particular address and port to a specified destination inside or across a network. In a common home-router example, a router may forward incoming TCP traffic on a public port to a web server on a private network. The router's public address and the internal server address are different, and the forwarding rule determines where matching traffic is sent.

Port forwarding does not make a service secure. Exposing a service to the Internet increases its reachability, so the service should be patched, securely configured, authenticated, and monitored. Only the ports required for the service should be exposed.

## Firewalls

A firewall applies rules to network traffic and decides whether matching traffic should be allowed, denied, or handled in another configured way. Firewalls can be implemented in host operating systems, routers, dedicated network appliances, cloud services, or other infrastructure.

A stateless firewall evaluates packets individually against configured rules. A stateful firewall tracks connection state and can make decisions based on whether a packet belongs to an established or related connection. The exact capabilities depend on the firewall implementation and configuration.

## Virtual Private Networks

A Virtual Private Network (VPN) creates a protected communication path across an underlying network, often the public Internet. VPNs commonly use tunnelling and cryptographic protection to allow remote users or separate networks to communicate securely. A VPN tunnel is a logical connection; it is not necessarily a dedicated physical path.

VPNs can be used for remote-access connections, where an individual device connects to an organisation's network, or site-to-site connections, where networks are connected through VPN gateways.

## PPP and VPN Technologies

Point-to-Point Protocol (PPP) is a data-link protocol historically used to establish direct links between two nodes. It supports link configuration and can support authentication mechanisms. PPP is not itself a VPN protocol, and describing it as the underlying transport for all VPN technologies would be inaccurate.

Point-to-Point Tunnelling Protocol (PPTP) was designed to tunnel PPP traffic across IP networks. PPTP is now considered obsolete and insecure for protecting sensitive communications because of weaknesses in its design and authentication/encryption options. It should not be selected for a new VPN deployment.

IPsec is a suite of protocols that can provide authentication, integrity, and confidentiality for IP traffic. It is commonly used for site-to-site and remote-access VPNs. Its security depends on the selected algorithms, key management, configuration, and implementation.

## Virtual Local Area Networks

A Virtual Local Area Network (VLAN) logically separates devices into distinct Layer 2 broadcast domains, even when they use the same physical switching infrastructure. VLANs can help organize networks and limit the reach of local broadcast traffic.

VLANs alone do not guarantee security between groups. Communication between VLANs normally requires Layer 3 routing, and access-control rules or firewall policies should be used to restrict which systems can communicate. Incorrect trunking, routing, or access-control configuration can undermine the intended separation.

## What I Learned

Port forwarding can make an internal service reachable from outside a network, but it must be configured carefully because it increases exposure. Firewalls control traffic through rules, and stateful firewalls also track connection state. VPNs use tunnelling and cryptographic protection to connect remote users or networks over an underlying network. PPP, PPTP, IPsec, and VLANs serve different purposes and should not be treated as interchangeable technologies.

The most important distinction is that network reachability and network security are not the same thing. Port forwarding and routing determine where traffic can go, while firewalls, authentication, encryption, and access-control policies help determine whether that communication is appropriate and protected.