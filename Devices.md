Devices are OpenVZ machines, KVM machines, or programmable devices.
See [[Device Types|DeviceTypes]] for a comparison of the different types.

## States
Devices have a certain state associated with them that determines their readiness and the possible actions. Interfaces always have the state of the device they belong to.
In the state _created_, the device or connector is part of the topology and stored in the ToMaTo database. In this state the element cannot be used but can freely be configured and manipulated. In this state the element consumes no resources.
The state _prepared_ means that the element is deployed to the ToMaTo testbed but is not ready to be used. For devices, this means that the device (usually a virtual machine) has been allocated and reserved but is not running, for connectors this means that all resources needed to run the connector have been reserved, and that all configuration that is needed to run the connector has been deployed to the ToMaTo testbed but the connector has not been started. In this state the element only consumes disk storage but no memory or no CPU power. As long as a device is in prepared, it will keep its _disk image_, so no data loss will occur when putting a device from _started_ to _prepared_.
The state _started_ means that the element is running and can be used. In this state the element consumes the most resources so elements that are not needed should be kept in a lower state if possible.
Note that the states of topologies that are not used for some time will be reduced to save resources. (See [[TopologyTimeout]] for more information.)
Note that though a topology does not have a real state, the maximal state of its elements is considered to be its state.

##State transitions
The process of bringing a topology element from the state created to prepared is called _prepare_, and the reverse is called _destroy_. The state transition from the state prepared to the state started is called _start_; the reverse is called _stop_.
State transitions of topology elements might be restricted because of the state of other elements of the topology.
For convenience, the topology offers state transitions that bring the whole topology to a certain state, even doing two consecutive state transitions to some elements and obeying the order of state transitions for the specific elements.

##Templates and Images
Every device has a template. When a device is prepared, this template will be used as its initial disk image. The disk image is a virtual hard disk which is set up to be the device's primary hard disk.
A template usually represents a pre-installed operating system, which has been optimized to run inside ToMaTo.
A disk image does not exist while the device is in state created. When a device is destroyed, its disk image will be deleted
It is possible to upload an own image or to download the current image. The disk image of a prepared device can also be exchanged by a template.
Some templates are restricted so that users need special permissions to use them. Please contact an administrator in case you need access to a restricted template.

##Performance Profiles
A device has a performance profile which limits its resource usage on the testbed. By default, only one profile can be used by users. If you need more performance on your devices, please contact an administrator.