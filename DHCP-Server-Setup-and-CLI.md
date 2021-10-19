### Setting up DHCP

To create your dhcp pool make sure you input all your correct subnet information from the table you made before you created your network. Enable DHCP and add all your subnets.

[CLI only](http://gyancs.in/how-to-configure-dhcp-in-cisco-router-using-packet-tracer/)

***

### How to create DHCP Pools

With the interface, go to services->DHCP

Then add your information for each range from your network maps.

**Make sure you hit add pool when you create a new range**

***

### Server Pool

This is the default pool dhcp will pull from if enabled. It also can't be removed so using it for management or setup is nice.

***

### Assigning IP Helper Addresses

**DHCP requests are broadcasts and cannot cross a router without help**

To get DHCP broadcats from your user VLAN you need to let the router know where to forward the request.

This is done with:

You need to enter the interface config for **each vlan** first then set the helper

`config, interface vlan x`

`ip helper-address [DHCP Server IP]`

***

### Notes on Using Packet Tracer

- Use Simulation mode and pining to trouble shoot
- Inspecting individual packets in simulation mode can sometimes tell you why you might have issues

***

### Issues

Sometimes weird errors occur. Saving configs and resetting network can fix sometimes.

-ex. STP packet made DHCP packet drop. Solution was to restart the router.

If some of your computers are not getting dhcp address start with cabling, then vlans, then trunk cables, then ip helper for each vlan.

-ex. in one lab I had a different vlan number on the switches and router.