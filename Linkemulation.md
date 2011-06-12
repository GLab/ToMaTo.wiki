# Link Emulation

Link emulation is an important feature for some experiments. Link emulation means that conditions of real networks and their effects on traffic are emulated in an environment with different conditions.


## ToMaTo capabilities

ToMaTo supports a basic set of conditions that are sufficient for a lot of cases. With ToMaTo, users can add _packet loss_, _delay_, and _bandwith limitation_ to existing connections. These conditions are applied to the data that flows over the connection additionally to the conditions that it already possesses. The conditions always apply for traffic in both directions. The emulated conditions can be changed any time (even on running connectors) in the [[GraphicalEditor]].


### Packet loss

Packet loss in ToMaTo in applied as a per-packet probability. This means that for a 20% loss ratio there is no guarantee that one of 5 packets gets lost or that ot most one of two packets gets lost. It might take a lot of packets until the number of lost packages is somewhere near to 20%.


### Delay

If delay is configured for a connection, packets on that connection are stored in a queue and sent when they are due. Currently the timing granularity depends on the frequency of kernel ticks which is 1ms for the modified kernel in the German-Lab testbed and 10ms for unmodified Proxmox kernels.


### Bandwidth limitations

If a bandwidth limitation is enabled on a connection, a token-based algorithm is applied to them. Tokens are produced with a fixed rate limited to a certain maximum. If there are tokens left, packets are sent immediately and the tokens are reduced. Otherwise the packets are put on hold and delayed until enough tokens have been produced. If that would take longer than a certain limit, the packet is simply dropped.


## Physical link statistics

As said before, the link emulation applies additionally to the existing conditions on the underlying links. To set up an experiment it is important to estimate these conditions. ToMaTo supports this by running periodic checks to measure delay and packet loss between all sites. The averages of these measurements can be viewed in the web-frontend in the admin section (accessible by all users).


## Other link emulation possibilities

If you need more that the built-in link emulation of ToMaTo you can use a KVM machine as the center of the network and add a link emulation software with your emulation rules.

Another way to do link emulation in ToMaTo is to use an entity outside ToMaTo (on a physical host) to do the link emulation and to get access to it via external network connectors.