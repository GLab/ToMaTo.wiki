# G-Lab Network Management
G-Lab Network Manager is a networking testbed, giving researchers the possibility to design and use virtual networking topologies consisting of devices and connectors.

The G-Lab Network Management utilizes Proxmox virtualization technology (OpenVZ and KVM), Tinc VPN and Dummynet link emulation to organize virtual machines in virtual topologies.

[[images/example1.png]]

German-Lab server: https://tomato.german-lab.de

## User Manual
 * [[UserTutorial]]: A simple guide that explains hot to setup a new topology
 * [[BuildUi]]: Help page for the graphical topology editor 
 * [[Wizard]]: A simple guide that explains how to quickly create large topologies using the wizard integrated into the topology editor
 * Devices: Specific details of the device types
   * [[KvmDevice]]
   * [[OpenVzDevice]]

## Evaluation
 * [[SpeedTest]]
 * [[EmulationTest]]

## Admin & Developer Manual
 * [[HostSetup]]: Host setup instructions
 * [[ToMaToInstallation]]: ToMaTo Installation instructions
 * [[TestEnvironment]]: How to set up a local test environment
 * [[DevelopmentCycle]]: How the development cycle looks like
 * [[license]]: License information
 * [StableReleases](https://fileserver.german-lab.de/files/glabnetman/releases/): Download a stable release of ToMaTo