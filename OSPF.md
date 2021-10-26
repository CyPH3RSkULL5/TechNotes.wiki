## Configuring OSPF

In order to configure OSPF on all the routers, go to the CLI

1. Create OSPF instance `router ospf instance_number`  1 is the most common 
2. You need to tell the router to advertise itself to directly connected networks

`#(config-router) network network_address wildcard_mask area 0`

Common wild card masks:

/24 = 0.0.0.255

/30 = 0.0.0.3

## Checking your Database

`show ip ospf database`

## OSPF Authentication

OSPF authentication is pretty cool. To get started make sure you have OSPF running on your environment using the steps above.

1. You have to setup the key on each interface

`interface [name]`

`ip ospf message-digest-key 1 md5 MYPASS`

2. Next you have to enable authentication on each interface as well. There are two ways of doing this.

- on the interface directly

`R1(config-if)# ip ospf authentication message-digest`

- or on the overall router

`R1(config)#router ospf 1`

`R1(config-router)#area 0 authentication message-digest`

[More Help](https://networklessons.com/ospf/how-to-configure-ospf-md5-authentication)

# Verification

To Verify use two different commands

`# show ip ospf interface [name]`

`# show ip ospf database`

## Potential Errors:

Make sure all your subnet masks are correct or else the wrong IPs will be forwarded.

Make sure each side of the router has ospf enabled and routing.