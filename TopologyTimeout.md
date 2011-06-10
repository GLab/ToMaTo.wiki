# Topology timeouts

Topologies that are not used for some time are shut down and removed to save resources.

## Timeout times

 * After 4 weeks without usage: Topology is stopped
 * After 8 weeks without usage: Topology is destroyed
 * After 12 weeks without usage: Topology is deleted

## Renewal
Renewing a topology means to setting the last usage date to the current date and thus postpone the timeouts. All actions executed via the frontend that change the topology somehow or show usage renew the topology:

 * topology changes
 * state changes
 * image upload/download
 * capture download
 * vnc view
Also the detail page of the topology shows a "renew" button to explicitly renew a topology.

Note: If you are accessing the topology only via ssh your usage cannot be recognized and the topology might timeout while being used. In this case please manually renew your topology.