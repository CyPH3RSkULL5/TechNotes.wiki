# Installing and DHCP Setup

***
## Installing DHCP
First download dhcp

_*centOS uses Yum_

`sudo yum install dhcp`

when prompted enter `y`

***

## Edit the config for the file

     subnet 10.0.5.0 netmask 255.255.255.0 {
         option routers 10.0.5.2;
         option subnet-mask 255.255.255.0;
         option domain-name "noah.local";
         option domain-name-servers 10.0.5.5;
         range 10.0.5.100 10.0.5.150

To quit vi / vim press Esc -> : -> command

Save: `wa`

Quit: `q`

# Start the service

`systemctl start dhcpd`

### Enable service start on Startup

`sudo systemctl enable dhcpd`

## Configure firewall

Lists the firewall settings/config: `firewall-cmd --list-all`

Add dhcp to firewall: `firewall-cmd --add-service=dhcp --permanent`

Reload firewall: `firewall-cmd --reload`

## On WKS01 Configuration

Change network settings to acquire IP and DNS automatically

## Checking for Workstation DHCP request Logs

on DHCP01 use the command `sudo cat /var/log/messages | grep wks01-noah`

Use the command `ipconfig /release` to get rid of current dhcp and use `ipconfig /renew` to acquire a new dhcp

# 3 Additional DHCP Packets / Items

1. DHCP Negative Acknowledgement Message
This is the message that is sent when a DHCP server recieves a request for an IP  that is invalid according to the scope. It sends a DHCP Nak Message to the client

![lab4](https://user-images.githubusercontent.com/36571775/93924259-7db45480-fce2-11ea-9ced-7d1731dd6680.png)

2. DHCP Decline
This packet is sent when the DHCP client determines the offered configuration parameters are different or invalid. The packet is sends a decline message to the server.

![labdhcpdecline](https://user-images.githubusercontent.com/36571775/93926645-c8839b80-fce5-11ea-9a03-c558ce636ce7.png)

3. DHCP Release
This packet is sent from the client to the server to release the IP address and cancel any time remaining on the lease.
![labdhcprelease](https://user-images.githubusercontent.com/36571775/93929170-76dd1000-fce9-11ea-8104-6fc10fdcb417.png)

4. DHCP Inform
If a client address has obtained IP address manually then the client uses a DHCP inform to obtain other local config parameters such as the domain name. 
![lab4dhcpinform](https://user-images.githubusercontent.com/36571775/93931408-beb16680-fcec-11ea-9f06-28e26c3dfaec.png)

