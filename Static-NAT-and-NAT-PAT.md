## STATIC NAT

When setting up static NAT make sure all your IPs are correct or else it gets very confusing.

The goal of Static NAT is to masquerade the source IP by statically mapping the IP as the public IP

**Configuration**

1. Enable your interfaces
2. set the ip address of each of your cables
3. Set the static routes on the routers

`interface [cable to configure]`

`(config)# ip route 30.0.0.0 255.0.0.0 20.0.0.1`

4. Next you have to define inside and outside the NAT to complete the connection or else it will fail.

go into the interface leading into your network

`interface fastEthernet 0/0`

`ip nat inside`

`exit`

on the cable leading away from your router

`interface serial 0/0/0`

`ip nat outside`

`exit`

this defines the two regions of the static nat.

***

PAT is helpful when you have few global ip addresses and hundreds of inside local address that need to be translated.

1. In order to set it up configure the IPs on your interfaces
2. Set the default route (gateway of last resort)

`ip route 0.0.0.0 0.0.0.0 30.0.0.2`

3. Define inside and outside interfaces *See Above

4. Create address pools for PAT to pull from

`(Config)# ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0`

5. Create an access list which defines the internal ips that can pull from the test pool

`access-list 1 permit 192.168.0.0 0.0.0.255`

6. You also have to assign the pool and access list to and interface so it knows where to pull all the conversion settings from

`(config)# ip nat inside source list 1 pool test overload`

7. VERIFY!! Use the `ip nat translations` command to view

Simulation mode packets will be helpful to debug any issues with the network.

Errors encountered:

- Certain static routes were not set
- The correct Ip range for use was not included in the permit pool

Solution: use simulation mode to see where packets are stopping and make sure the route is correct.