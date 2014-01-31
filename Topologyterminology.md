# Topology Terminology

## Topology elements
A network topology consists of two types of components. [[devices|Devicetypes]] are active components like computers that run the software of the experiment and are the only sources and sinks of data. [[connectors|ConnectorTypes]] are network components like switches. A [[connection|Connections]] is the link between devices and/or connectors that transports the networking data and can be configured to have certain link characteristics. The endpoint of a Connection at a device or connector is called _interface_. Interfaces can be configured with addresses and have a unique name so that they can be accessed from the device. Devices, connectors, connections, and interfaces are called _Topology Elements_.

[[images/example1.png]]

The example above contains five devices named "server", and "client1" to "client4". It also contains three connectors, two switches called "switch1" and "switch2" and an external network called "Internet". The connections between the connectors and the devices are shown as black lines with square handles in the middle. The interfaces of the devices are shown as brown circles drawn in the direction of the connection they belong to.

## States
Devices and connectors have a certain state associated with them that determines their readiness and the possible actions. Interfaces always have the state of the device they belong to.
In the state _created_, the device or connector is part of the topology and stored in the ToMaTo database. In this state the element cannot be used but can freely be configured and manipulated. In this state the element consumes no resources.
The state _prepared_ means that the element is deployed to the ToMaTo testbed but is not ready to be used. For devices, this means that the device (usually a virtual machine) has been allocated and reserved but is not running, for connectors this means that all resources needed to run the connector have been reserved, and that all configuration that is needed to run the connector has been deployed to the ToMaTo testbed but the connector has not been started. In this state the element only consumes disk storage but no memory or no CPU power. As long as a device is in prepared, it will keep its _disk image_, so no data loss will occur when putting a device from _started_ to _prepared_.
The state _started_ means that the element is running and can be used. In this state the element consumes the most resources so elements that are not needed should be kept in a lower state if possible.
Note that the states of topologies that are not used for some time will be reduced to save resources. (See [[TopologyTimeout]] for more information.)
Note that though a topology does not have a real state, the maximal state of its elements is considered to be its state.

##State transitions
The process of bringing a topology element from the state created to prepared is called _prepare_, and the reverse is called _destroy_. The state transition from the state prepared to the state started is called _start_; the reverse is called _stop_.
State transitions of topology elements might be restricted because of the state of other elements of the topology.
For convenience, the topology offers state transitions that bring the whole topology to a certain state, even doing two consecutive state transitions to some elements and obeying the order of state transitions for the specific elements.