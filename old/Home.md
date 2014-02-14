# ToMaTo - Topology Management Tool
The Topology Management Tool (ToMaTo) is a networking testbed, giving researchers the possibility to design and use virtual networking topologies consisting of devices and connectors. ToMaTo utilizes Proxmox virtualization technology (OpenVZ and KVM), Tinc, VPN, and Dummynet link emulation to organize virtual machines in virtual topologies.

## User Manual
The user manual covers topics of major interest for ToMaTo users.


 * [[Topology Terminology|TopologyTerminology]]
 * The [[Graphical Editor|GraphicalEditor]]
 * [[Devices]]
   * [[Device Types|DeviceTypes]]
     * [[OpenVZ|OpenVZDevice]]
     * [[KVM|KVMDevice]]
     * [[Programmable Device (Repy)|ProgrammableDevice]]
   * [[Console Access|Consoleaccess]]
   * [[Templates]]
   * [[Executable Archives|ExecutableArchives]]
 * [[Connections]]
   * [[Link Emulation|LinkEmulation]]
   * [[Packet Capturing|PacketCapturing]]
 * Features
   * [[Collaboration|TopologyPermissions]]
 * [[API Usage|APIUsage]]

* Evaluation
  * [[SpeedTest]]
  * [[EmulationTest]]

## Administrator Manual
The administrator manual covers topics of major interest for ToMaTo administrators.

 * [[ToMaTo's architecture|Architecture]]
 * [Installation of ToMaTo components](http://tomato.readthedocs.org/en/latest/)

###Configuration of ToMaTo
 * [[Organizations]]
   * [[Sites]]
   * [[Hosts]]
 * [[Resources]]
   * [[Templates]]
   * [[Performance Profiles|Profiles]]
 * [[User Accounts|UserAccounts]]
   * [[User Permissions|UserPermissions]]

## Developer Manual
The developer manual covers topics of major interest for ToMaTo developers.

 * [[APIDocumentation]]
 * How to set up a local [[TestEnvironment]]
 * [[License]] information