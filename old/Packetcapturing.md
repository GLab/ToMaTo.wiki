# Packet Capturing

Packet capturing can help to trace packages through the network and analyze communication streams.

## ToMaTo capabilities
ToMaTo supports capturing of packets on connections on Tinc-based connectors. The capturing can be enabled in the [[Graphical Editor|GraphicalEditor]] in the properties of the connection. The captured packets are saved to a rotating set of files holding at most 50 MB of data. The capture files can be downloaded by clicking the "download capture" button in the control panel of the connection, or can be viewed via [CloudShark](http://cloudshark.org).
Alternatively, captures can be configured to be live-viewable by WireShark. In this case, the Editor will give advice how to set it up in its right-click menu.

The timestamp in the capture files do not exactly correspond with the time of sending the packet in the virtual machine since the scheduling might introduce a delay. However the timestamp is guaranteed to be between the time of sending and the time of the forwarding to the connection.

Also note that hosts (which are distributed over multiple continents) may have a clock offset to each other, which is usually below 1s.

## Filter syntax

Capturing can be set up to filter packets to capture. The full syntax of filter expressions are described in the [pcap man page](http://www.tcpdump.org/manpages/pcap-filter.7.html)

Some examples:
* `port 80`
* `host 10.0.0.1`
* `proto udp`, `proto tcp`, `proto icmp`
* `tcp[tcpflags] & (tcp-syn|tcp-ack) != 0`

The filters on addresses (port and host) match on destination and source. This can be changed by prepending `src` or `dst` (e.g. `dst port 80`).
These conditions can be combinded using the keywords `and` and `or`.


## Analysis programs

ToMaTo generates capture files in the [pcap format](http://en.wikipedia.org/wiki/Pcap). When downloaded from the hosts multiple capture files are packed into a tar.gz archive.

The capture files created by ToMaTo can be used by a lot different programs:

* [Wireshark](http://www.wireshark.org) - a graphical pcap explorer an analysis tool
* [Cloudshark](http://www.cloudshark.org) - a web-based pcp explorer with a similar UI to Wireshark
* [tcpreplay](http://tcpreplay.synfin.net/) - a Linux tool to replay pcap files