### Setting up a DHCP pool

To create your dhcp pool make sure you input all your correct subnet information from the table you made before you created your network. Enable DHCP and add all your subnets.

***

### Working with serverPool

ServerPool is the default pool and can't be removed. This can be used for management.


***

### Assigning IP Helper Addresses

**DHCP requests are broadcasts and cannot cross a router without help**

To get DHCP broadcats from your user VLAN you need to let the router know where to forward the request.

This is done with:

You need to enter the interface config for each vlan first then set the helper

`config, interface vlan x`

`ip helper-address [DHCP Server IP]`

***

### Issues

none currently. To be updated :)