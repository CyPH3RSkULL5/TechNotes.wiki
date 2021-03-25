## Intro

If you are using a CentOS8 Machine it will have some new and different features from CentOS7. For this lab we will use a different tool to configure the network, setup a web based management console, join our machine to our domain for domain login, and setup web based management for all our linux machines.

***

## Pre-Req - Network Configuration

First we want to secure ssh to our box. This can be done by editing your SSH config file and turning off root login. See the link for an example:

[Securing SSH](https://github.com/CyPH3RSkULL5/TechNotes/wiki/Lab-4.1-Securing-SSH)

***

## Changing your IP address with nmcli

There are a variety of [nmcli commands](https://www.tecmint.com/nmcli-configure-network-connection/) that can be used to edit your network adapters settings. For the purposes of this lab we need to change our IP address. To do this we need to:

1. Turn off the adapter: `nmcli con down <network adapter>`
2. Change the IP: `nmcli con mod <connection> ip4 <new-ip-address>`
3. Turn on the Adapter: `nmcli con up <network adapter>`

Cockpit Web Console - CentOs
https://www.tecmint.com/install-cockpit-web-console-in-centos-8/


Cockpit Web Console - Ubuntu
https://computingforgeeks.com/how-to-install-cockpit-on-ubuntu-18-04-debian-9/

Joining Centos8 to Domain

[Past Documentation on Joining to domain](https://github.com/CyPH3RSkULL5/TechNotes/wiki/Linux-Domain-Join)

https://computingforgeeks.com/join-centos-rhel-system-to-active-directory-domain/

