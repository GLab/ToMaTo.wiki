# Connector Types

ToMaTo currently supports four types of connectors: External networks and the three Tinc-based connectors hub, switch and, router.

## Tinc-Based Connectors

The three connectors hub, switch, and router are based on the VPN software [Tinc](http://www.tinc-vpn.org). Each of these connectors creates a VPN including all connected devices. The VPN does not have any contact to the outside world or other topologies.

Tinc creates a peer-to-peer network that forms the VPN, so there is no server. The internal topology of the connector is full mesh for low connection numbers and a more complex well scaling hierarchical structure for larger connection counts. The connection determination algorithm will take care that traffic will take short ways. I.e. traffic between VMs on the same host will not leave that host and traffic between VMs of the same site will not leave that site. This way that latencies will be roughly similar to fully connected network.
Tinc connectors are pretty fast and can handle traffic of more than 100 Mbps. To increase the performance the encryption of the VPN has been deactivated, i.e. from a security perspective the Tinc-based connectors are like VLan tags.

The three connectors hub, switch and router are different semantics that can be configured within Tinc.

### Hub connector
The hub connector is the most basic connector type that Tinc offers. It offers a layer-2 connectivity that just sends packets from one connection to all other connections.
Since this is very inefficient in most situations the switch connector is more useful.

### Switch connector
The switch connector is an advanced version of the hub connector. Like the hub connector it offers layer-2 connectivity but reduces traffic by only sending the packet to its destination if that is known. To keep track of the destinations the switch keeps an SAT a source address table that contains address-connection pairs. When a packet is sent into the network the MAC address of the sender is associated with the incoming connection. If the SAT contains the destination MAC address the packet is only sent to the connection of it, otherwise it is sent to all other connections like the hub does.

Since this connector is more efficient than the hub and is layer-3 angostic, it should be the preferred one the three.

### Router connector
The router connector uses knowledge of the IP addresses to forward packets to the destination. To enable the forwarding, for each connection a subnet and a router address must be configured. The router connector then emulates one router with the given address for each connection. Inside the device, the router address must be configured as gateway (default route) and the subnet must be configured and netmask.

Since router connectors require more configuration steps and do not allow non-IP traffic it should only be used for special setups.

## External networks
External networks are layer-2 bridges to networks outside of ToMaTo. External networks have a type that describes which kind of layer-2 network it is. The most common type is the Internet but also other types for  specific networks exist. External networks also have a group to distinguish different layer-2 networks of the same type. In the case of the internet each site forms its own group if the sites do not have layer-2 connectivity. Users can select a type and group of external network for the connector or just give a type and leave the group up to ToMaTo.

The bridging into the external network is done on one host and all devices must be deployed to that host. ToMaTo will handle this requirement automatically when deploying devices that are connected to external network connectors but already deployed devices can only be connected to external networks present at that host.

Depending on the network type and group different usage policies exist. E.g. in the German-Lab testbed on the internet networks dhcp must be used to obtain IP addresses.
Since external networks can connect topologies to the Internet, they can be used to enable SSH access to the devices.

Note that devices that are exposed to the internet must be carefully secured against hacking attempts.