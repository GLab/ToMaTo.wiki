# Editor Settings

## Safe mode
The safe mode is enabled per default on new topologies. It prevents accidental data loss when users click the topology destroy or stop buttons in the menu by asking for a confirmation.
Experimenced users can disable this safety checks.

## Design helpers
To help users build nice-looking topologies, the two options "Snap to grid" and "Fixed positions" exist.

Snap to grid will make all moved elements snap to an invible grid. This way it is easier to align elements.

Fixed positions will disallow any element movement. This will help prevent accidental element dragging.


## Colorify segments
The option colorify segments will when activated display the links in colors. Links in the same network segment (layer 2 network) will get the same colors to make it easier to identify network segments. Network segments consisting only of one link will be displayed in black as normal.

Switches and external networks do not seperate network segments while other elements like virtual machines do by default. This setting can be changed in the attribute window of the virtual machine ("Segment seperation"). Note that this setting will only help the display and does not change the actual forwarding behavior.


## Debug mode
The debug mode activates an addtional "Debug" button in each elements right-click menu that displays internal information about this element. This can help developers and administrators to debug certain situations.