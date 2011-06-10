# Wizard Tutorial

## General Information

In this tutorial you will learn how to create large topologies using the wizard integrated in the topology editor.

The tutorial assumes that you already read and understood the basic UserTutorial and that you have opened the topology editor.

[[images/wizard/image1.small.jpg]][(large image)](images/wizard/image1.jpg)

The upper most button of the palette on the left of the editor shows a "Wizard" icon.

All wizard functionality can be used by clicking this icon.

There are two main functionalities of the wizard:

 * If you click the icon without having selected any components of the topology, you can create a new topology.
 * If you select existing hosts of the topology and then click the icon, you can connect the existing hosts as a new topology.

An example is given below.

## Creating a large example topology

In the following, we will use the wizard to create a large example topology:

First, we want to create a star with 5 hosts around a central host and place it on the upper left side of the editor.

Therefore, we first open the wizard by clicking the icon.

[[images/wizard/image1.small.jpg]][(large image)](images/wizard/image1.jpg)

The appearing dialog allows to configure the automatic topology that should be created. You can chose one of currently five different topology types, provide the number of nodes the topology should contain. Furthermore, you can define device information that will be setup for all nodes of the topology. If you select "additional Internet connection", an Internet node will be add to the topology and all nodes will be connected to this node to obtain a public IP interface.

[[images/wizard/image2.small.jpg]][(large image)](images/wizard/image2.jpg)

We configure the desired star around host...

[[images/wizard/image3.small.jpg]][(large image)](images/wizard/image3.jpg)

... and click "create".

[[images/wizard/image4.small.jpg]][(large image)](images/wizard/image4.jpg)

Then, we drag the area to the place where the topology should be created.

[[images/wizard/image5.small.jpg]][(large image)](images/wizard/image5.jpg)

If we click "create topology", the topology is created.

[[images/wizard/image6.small.jpg]][(large image)](images/wizard/image6.jpg)

Analogeously, we add a full mesh topology with 4 hosts.

[[images/wizard/image7.small.jpg]][(large image)](images/wizard/image7.jpg)
[[images/wizard/image8.small.jpg]][(large image)](images/wizard/image8.jpg)
[[images/wizard/image9.small.jpg]][(large image)](images/wizard/image9.jpg)

And a ring topology with 6 hosts, having an additional Internet connection.

[[images/wizard/image10.small.jpg]][(large image)](images/wizard/image10.jpg)
[[images/wizard/image11.small.jpg]][(large image)](images/wizard/image11.jpg)
[[images/wizard/image12.small.jpg]][(large image)](images/wizard/image12.jpg)

Finally, we want to combine the higlighted nodes of the three sub-topologies to one fully meshed topology.
Therefore, we select these nodes...

[[images/wizard/image12.small.jpg]][(large image)](images/wizard/image12.jpg)

...click the wizard icon...

[[images/wizard/image13.small.jpg]][(large image)](images/wizard/image13.jpg)

...and create the topology.

[[images/wizard/image14.small.jpg]][(large image)](images/wizard/image14.jpg)

