User permissions or *flags* change a user's permission, or the behavior of the testbed.

An **administrator** is someone who manages users. A **host manager** is someone who manages hosts and sites.

##Organization-internal vs. Global
User management or host management permissions can each be set global or organization-internal.
If a permission is set organization-internal, this means that the user only has control over users or hosts of their own organization. If it is set globally, the user has control over users/hosts of all organizations.

##User management
* **Admin**: Allow to change settings or permissions of user accounts.
* **Topology Owner/Manager/User**: The user has these [[topology permissions|TopologyPermissions]] on every topology.
* **Admin Contact**: The user receives emails directed at admins.

##Host management
* **Hosts manager**: Allow to add, edit or remove hosts and sites.
* **Host contact**: Receive emails directed at host managers.

##User permissions
* **No Topology Create**: Forbid to create new topologies.
* **Over Quota**: Forbid to allocate resources on hosts. This means that the user cannot prepare or start devices.
* **Restricted Profiles**: Allow to use restricted [[performance profiles|Profiles]] (this is forbidden by default)
* **New Account**: The user appears in the "unapproved accounts" list.

##Other
* **Debug**: The user can see all information.
* **NoMails**: The user will not receive any emails.