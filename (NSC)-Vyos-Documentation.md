## Setting a Hostname

The configure command puts the terminal into configuration mode. This is similar to cisco's config mode.

This command sequence will set the hostname of the device
```
configure
set system host-name fw1-yourname
commit
save
exit
```

## Setting the interfaces

For this assignment we are funneling our traffic through the firewall and need multiple network interfaces. Below the commands to achieve this are listed with an example instead of all the different interfaces.

***

**Important note**

use show interfaces to see interface configuration.

`show interfaces`

if your interfaces say they are configured with DCHP this needs to be removed unless you are using it. To do this input the ocmmand

`delete interfaces ethernet [interface name] [address] dhcp`

***

### Setting specific descriptions to interfaces

```
configure
set interfaces ethernet eth0 description SEC350-WAN
commit
save
exit
```

### Setting specific _Addresses_ to interfaces

```
configure
set interfaces ethernet ethX address IPADDRESS/MASK
commit
save
exit
```
***

## Configuring NAT and DNS forwarding

Make sure you configure the parameters to what is needed

```
configure
set nat source rule 10 description "NAT FROM DMZ to WAN" ### Description
set nat source rule 10 outbound-interface eth0 ### specify interface where you want the rule zone to go too
set nat source rule 10 source address 172.16.50.0/29 ### specify source address
set nat source rule 10 translation address masquerade
commit
save
```
