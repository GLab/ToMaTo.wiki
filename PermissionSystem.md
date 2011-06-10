# The permission system

## User types
The permission system distinguishes between two types of users:
 * Normal users can only work with topologies and not modify the testbed.
 * Administrators have extended access. They can manage hosts, templates, see running tasks and errors.

## User roles
User roles determine the privileges of a user on a topology. So there exist three roles for topologies:

### User
The user can access a topology to use it but not modify it.
The role includes the following permissions:

 * View the topology (Graphical UI and XML)
 * Start and stop the topology or single components
 * Access the console of devices

### Manager
The manager can access and modify a topology.
The role includes the following permissions:

 * All of the user permissions
 * Modify the topology
 * Prepare and destroy the topology or single components
 * Upload and download device images
 
### Owner
The owner has complete access to the topology.
The role includes the following permissions:

 * All of the user and manager permissions
 * Delete the topology
 * Set permissions on the topology
Administrators have owner access to all topologies.