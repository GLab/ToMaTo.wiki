# ToMaTo - Topology Management Tool
The Topology Management Tool (ToMaTo) is a networking testbed, giving researchers the possibility to design and use virtual networking topologies consisting of devices and connectors. ToMaTo utilizes Proxmox virtualization technology (OpenVZ and KVM), Tinc VPN and Dummynet link emulation to organize virtual machines in virtual topologies.

## [[User Manual|UserManual]]
The user manual covers topics of major interest for ToMaTo users.


 * [[Topology Terminology|TopologyTerminology]]
 * The [[Graphical Editor|GraphicalEditor]]
 * [[Devices]] and [[Device Types|DeviceTypes]]
   * [[OpenVZ|OpenVZDevice]]
   * [[KVM|KVMDevice]]
   * [[Programmable Device (Repy)|ProgrammableDevice]]
 * [[Connections]]
   * [[Link Emulation|LinkEmulation]]
   * [[Packet Capturing|PacketCapturing]]
   * [[Executable Archives|ExecutableArchives]]
 * [[API Usage|APIUsage]]

* Evaluation
  * [[SpeedTest]]
  * [[EmulationTest]]

## [[Administrator Manual|AdministratorManual]]
The administrator manual covers topics of major interest for ToMaTo administrators.

 * [[TestbedSetup]] explains how to run your own ToMaTo testbed
 * [[HostSetup]] instructions
 * [[ToMaToInstallation]] instructions

## [[Developer Manual|DeveloperManual]]
The developer manual covers topics of major interest for ToMaTo developers.

 * [[APIDocumentation]]
 * How to set up a local [[TestEnvironment]]
 * [[License]] information