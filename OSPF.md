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

Potential Errors:

Make sure all your subnet masks are correct or else the wrong IPs will be forwarded.