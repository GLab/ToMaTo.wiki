# Topology Terminology

## Topology elements
A network topology consists of two types of components. [[devices|Devicetypes]] are active components like computers that run the software of the experiment and are the only sources and sinks of data. [[connectors|ConnectorTypes]] are network components like switches. A [[connection|Connections]] is the link between devices and/or connectors that transports the networking data and can be configured to have certain link characteristics. The endpoint of a Connection at a device or connector is called _interface_. Interfaces can be configured with addresses and have a unique name so that they can be accessed from the device. Devices, connectors, connections, and interfaces are called _Topology Elements_.

[[images/example1.png]]

The example above contains five devices named "server", and "client1" to "client4". It also contains three connectors, two switches called "switch1" and "switch2" and an external network called "Internet". The connections between the connectors and the devices are shown as black lines with square handles in the middle. The interfaces of the devices are shown as brown circles drawn in the direction of the connection they belong to.

