### How to determine net Id and host id

EX: 236.153.42.225/22

x.x.00101010.x

x.x.001010|10.x

Net ID
236.153.40.0

Host ID
0.0.2.225

***

### CLI Modes on Cisco Switch and Router

**enable** : elevated user

**config** : configuration mode

**config-if** : configure interface mode

***

### Commands to create VLANS on a Switch

* You can write all of your commands in a text document and copy and paste them in so you dont have to write them all 1x1

`(config)interface range FastEthernet 0/x-y (let's you configure multiple ports at one time)`

`(config-if-range)switchport access vlan x (defines the vlan for all ports in the range)`

***

### Setting access and trunk ports on a switch

`enter config mode`

`interface [cable]`

`switchport mode trunk`

`Switchport trunk allowed <vlan or vlan range>`

### Configure interfaces in "ranges"

`(config)ip routing (turns on routing on multilayer switches)`

`(config)interface vlan 100 (brings you into vlan interface config mode)`

`(config-if)ip address 10.25.100.1 255.255.255.0 (set the ip address of 10.25.100.1 for vlan 100 on a routing switch)`

***

To configure multi layer switch interfaces

Enable `ip routing`

go into the interface

`no switchport`

`ip address [ip] [mask]`

***

Saving Configs

in enable

`copy running-config startup-config`