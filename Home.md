# ToMaTo - Topology Management Tool
The Topology Management Tool (ToMaTo) is a networking testbed, giving researchers the possibility to design and use virtual networking topologies consisting of devices and connectors. ToMaTo utilizes Proxmox virtualization technology (OpenVZ and KVM), Tinc VPN and Dummynet link emulation to organize virtual machines in virtual topologies.

## [User Manual](UserManual)
The user manual covers topics of major interest for ToMaTo users.

  * [[UserTutorial]]: A simple guide that explains hot to setup a new topology
  * [[BuildUi]]: Help page for the graphical topology editor 
  * [[Wizard]]: A simple guide that explains how to quickly create large topologies using the wizard integrated into the topology editor
  * Devices: Specific details of the device types
    * [[KvmDevice]]
    * [[OpenVzDevice]]
  * Evaluation
    * [[SpeedTest]]
    * [[EmulationTest]]

## [Administrator Manual](AdmininstratorManual)
The administrator manual covers topics of major interest for ToMaTo administrators.

 * [[HostSetup]]: Host setup instructions
 * [[ToMaToInstallation]]: ToMaTo Installation instructions

## [Developer Manual](DeveloperManual)
The developer manual covers topics of major interest for ToMaTo developers.

 * [[TestEnvironment]]: How to set up a local test environment
 * [[DevelopmentCycle]]: How the development cycle looks like
 * [[license]]: License information