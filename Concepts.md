# Concepts & Terminology

## The topology

The topology is the central abstraction of ToMaTo. Topologies can contain virtual machines and network elements as well as connections between these elements.

[[images/example1.png]]


### Elements

### Connections

### States and state changes

### Attributes and actions


## Differences to other networking testbeds

This list contains the major differences to other networking testbeds:

* **Changes during experiment**: In contrast to most other networking testbeds, topologies in ToMaTo can be changed durin an experiment. This not only includes network configuration and link emulation but also the connections and even the devices of the topology. It is possible to add new devices and change the wiring during an experiment.
* **Control via VNC by default**: Devices in ToMaTo are controlled via VNC by default. If the device is connected to the Internet, it is also possible to [[control the device via network|TopologyControl]].
* **Explicit definition of connectivity**: In ToMaTo, all network connectivity must be defined on the topology. There is no implicit Internet connection to all devices, this conection has to be defined explicitly.
* **No operating support needed**: ToMaTo does not need support from the operating systems in the virtual machines for its basic functionality. Virtual networks are set up without the help of the operating system and are completely transparent to it.
* **Tools included in the testbed**: Most of the features that users of other testbeds need to use seperate tools for are already embedded in the ToMaTo testbed in a way that is completely transparent to the operating system. This includes link emulation and packet capturing.