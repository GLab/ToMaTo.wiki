# ToMaTo Architecture

ToMaTo consists of three modules, the _host system_, the central _backend_ and the _webfrontend_.

[[images/architecture.png]]

## Host system

The host system runs on all [[hosts]] of the experimental facility and offers virtualized resources to be
controlled by the central backend. The host hypervisor consists of a Linux operating system with the following major components installed:

- Proxmox VE as virtualization tool for virtual machines
- Tinc as virtualization tool for virtual networks
- TC/Netem as link emulation tool

The host component allows the central backend to conﬁgure and control these tools via SSH.

### Sites and Organizations
For easier management, hosts are devided into [[sites]]. A site consists of multiple hosts which are on the same topological location.

Every site belongs to an [[organization|Organizations]]. User permissions can be set so that a certain user may only configure the hosts and sites belonging to their organization.


## Backend

The backend is realized as a central component to allow easy resource management. It distributes the virtual machines evenly across the physical hosts to balance the load on those hosts. To keep the host environment as simple as possible the backend contains all program logic and uses SSH to execute commands on the hosts. 

The backend also manages user authentication and authorization and provides very basic accounting. Using [[AuthenticationPlugins]], existing user accounts can be easily integrated into the backend.

The backend offers an XML RPC interface to be used by frontend tools. Currently only one real frontend exists, but the API is generic enough to allow for other frontends as well.


## Webfrontend

The main ToMaTo frontend consists of a website that allows users to create and edit their topologies using a [[GraphicalEditor]] and to manage the topologies, devices and connectors

Users can also access their devices using a built-in VNC viewer. Administrators can use a special section to access debugging information, manage the physical hosts and carry out various administrative tasks.
