In order to allow multiple users to collaborate on the same topology, it is possible to give users certain permissions on a topology.

### User
The user can access a topology to use it but not modify it.
The role includes the following permissions:

 * View the topology (Graphical UI and XML)
 * Start and stop the topology or single components
 * Access the console of devices

### Manager
The manager can access and modify a topology.
The role includes the following permissions:

 * All of the *user* permissions
 * Modify the topology
 * Prepare and destroy the topology or single components
 * Upload and download device images
 
### Owner
The owner has complete access to the topology.
The role includes the following permissions:

 * All of the *user* and *manager* permissions
 * Delete the topology
 * Set permissions on the topology

An owner cannot change their own permission, to ensure that always one owner exists for a topology.