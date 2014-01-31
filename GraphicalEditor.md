#Graphical Editor

The graphical editor allows users to edit their topology, manage the topology elements and access the devices. It is completely written in Javascript, so a compatible browser with activated Javascript is needed.

All actions on the topology are immediately executed, there is no save button or undo button.


##Overview
[[images/editor/editor1.png]]
The interface of the editor is split into two parts: The menu and the workspace.

The workspace shows a representation of the topology. Elements can be added, moved, configured, connected and deleted. Everything in it has a right-click menu for further options.
INSERT IMAGE: RIGHT_CLICK MENU
The menu offers additional options.

###Menu

####Home
The home tab represents the most common tasks. A special case is the "Modes" group, which sets the function of the left mouse button. The topology control group offers options to change the state of all elements at once. The common elements group offers the most common elements, which can also be found in the devices or network tab.

####Devices and Network
The devices tab offers a list of all available templates. Click an element, and then click somewhere in the workspace to place the element here (Note: Drag&Drop does not work).

The network tab works in the same way as the devices tab, but offering network elements instead of devices.

####Topology
The topology tab contains options which are specific to the topology, like user permissions, export, notes, etc.

 * *Notes*: write or read notes for the topology. Notes can be configured to automatically show up when the editor is opened.
 * *Resource usage*: Show a graph of the topology's resource usage
 * *Rename*: Rename the topology.
 * *Export*: Export the topology. This does not export disk images. After an import, everything will be in state _created_.
 * *Delete*: Delete the topology and all its elements.
 * *Users & Permissions* Add users to the topology according to the [[topology permission system|TopologyPermissionSystem]].

####Options
The options tab is used to configure the editor's behavior. Options are saved per topology.
 * *Safe mode*: Ask before stopping or destroying elements. Do not allow to delete the topology as long as it has elements on it.
 * *Snap to Grid*: Elements will not move freely, but align on a grid, if enabled. Enabling it will not move your elements from their current position, even if they are not aligned.
 * *Colorify Segments* Connections will be painted in colors according to network segments. Network segments are seperated by devices, but not by network elements. Devices can be configured not to seperate segments.
 * *Fixed Positions*: Do not allow to move elements
 * *Debug mode*: Add the _Debug_ menu entry to every right-click menu. This will show the element's ]]API representation|APIDocumentation]]

