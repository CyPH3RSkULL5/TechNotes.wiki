## Intro

If you are using a CentOS8 Machine it will have some new and different features from CentOS7. For this lab we will use a different tool to configure the network, setup a web based management console, join our machine to our domain for domain login, and setup web based management for all our linux machines.

***

## Pre-Req - Network Configuration

First we want to secure ssh to our box. This can be done by editing your SSH config file and turning off root login. See the link for an example:

[Securing SSH](https://github.com/CyPH3RSkULL5/TechNotes/wiki/Lab-4.1-Securing-SSH)

***

## Changing your IP address with nmcli

There are a variety of [nmcli commands](https://www.tecmint.com/nmcli-configure-network-connection/) that can be used to edit your network adapters settings. For the purposes of this lab we need to change our IP address. To do this we need to:

1. Turn off the adapter: 

`nmcli con down <network adapter>`

2. Change the IP: 

`nmcli con mod <connection> ip4 <new-ip-address>`

3. Turn on the Adapter: 

`nmcli con up <network adapter>`

***

## Web Based Linux Management System - Cockpit

The Cockpit is a web console with an easy to use web-based interface that enables you to carry out administrative tasks on your servers. Also being a web console, it means you can also access it through a mobile device as well.

### CentOS7 + CentOS8

Install
`yum -y install cockpit`

start and enable the service

`systemctl start cockpit.socket`

`systemctl enable --now cockpit.socket`

`systemctl status cockpit.socket`

Make sure you let the service through your firewall

`firewall-cmd --add-service=cockpit --permanent`

`firewall-cmd --reload`

### Installing on Ubuntu

make sure you client is updated

`sudo apt update`

install

`sudo apt install cockpit`

### Logging In

Got to https://machinehostname:9090

***

### Joining Centos8 to Domain

Joining to the domain was very similar to a past lab so here is the link: 

[Past Documentation on Joining to domain](https://github.com/CyPH3RSkULL5/TechNotes/wiki/Linux-Domain-Join)

## Adding other computers to the monitor

First we install the dashboard component to our cockpit

`sudo dnf install cockpit-dashboard`

**You have to logout of your account in order for this to take affect**

As long as your machines you want to monitor have cockpit installed you should be able to add them by going to dashboard, click the plus button, either put in your IP or FQDN and login to an account.

[[Video] (https://drive.google.com/file/d/1vz8J-3OvHFebUI7S91Zk2pYEz4UzHKKD/view?t=7)