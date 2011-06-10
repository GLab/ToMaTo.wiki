# BuildUi, the graphical topology editor

The graphical editor BuildUi is a highly adapted version of the Emulab editor. Its license is GPL version 3.

## Overview

The interface of the editor has three major parts. The first part is the palette on the left that contains all usable network elements and a trash bin. The second part is the working area in the middle where the topology is displayed. The third and last part is the properties area on the right where properties of selected elements can be seen and changed.

## Adding and removing elements
Elements can be added to the topology by dragging the matching prototype element from the palette into the working area. The element will be created at the position where it has been dropped.
Elements can be moved simply with drag and drop.
To remove an element from the working area and thus from the topology the element must be dragged and dropped onto the trash bin in the palette.
Single elements can be selected by clicking on them. To select multiple elements the shift key must be pressed while clicking on them.

## Connecting elements
To connect elements first the source element(s) must be selected. This element(s) can be connected to a matching element by pressing the control key while clicking on the element. New connection(s) will be created between the connected elements. This means that per connection a new interface on the device will be created and then connected to the connector.

Note:

- Connectors and devices can only be connected with each others and not with elements of the same kind.
- Interfaces are bound to the connection, there are no unconnected interfaces and no connections without interface.
- The connection can be removed like an element by dragging the connection (on its handle) to the trash bin.

## Editing properties
The properties of selected elements, connections and interfaces can be seen and edited in the properties area on the right. The properties will be automatically saved.
When multiple elements of the same type are selected there properties are combined into one panel. When those elements have different properties the property will be shown as "multiple". Changing a property on a combined property panel will change the properties of all matching elements.

## Wizard
The graphical editor has been equipped with an automatic "Wizard" for topology creation. This Wizard allows automatic creation
of a previously configured number of identical hosts, to arrange these hosts in an ordered way inside the working area and to connect these nodes to each other in a predefined topology structure and with automatically assigned IP-addresses and host names.

## Saving the work
The topology will only be saved when the "create/modify" button on the bottom of the properties area is pressed. When the editor is closed, the work is lost.
