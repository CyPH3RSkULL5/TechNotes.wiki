### Using OSPF and BGP

Make sure you set the default route

`ip route 0.0.0.0 0.0.0.0 [ip]`

`ip default-network` - This propagates the static route to the default.

Then send the default route to other routes in the ospf area

`default-information originate`

Once the BGP zone is setup later you have to distribute the ospf in bgp

`(config-router/bgp)# `redistribute ospf 1` 

***

### Setting up BGP

**Creating the instance**

`(config)# router bgp [current router zone number]`

**Identify neighboring routers**

`(config-router)# neighbor [neigbor ip not 0] remote-as [zone number of neighbor]`

**advertise the connected networks**

`(config-router)# network [sub ip] mask [ip mask]`

***

### Verification

Use these commands to verify

`router# sh ip route` look at the connections and make sure all necessary ones are present

### Issues

- If the default route is not working make sure your interface ip's are correct

- The `default-network [ip]` command is used to propagate after you set the staic route