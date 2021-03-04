# Routing and Windows Setup

This Lab is similar to previous labs follow instructions from previous notes until new changes occur.

[Firewall Setup and WKS01 Configuration](https://github.com/CyPH3RSkULL5/TechNotes/wiki/LAB-1-Environment-Setup)

* If you encounter a firewall issue of not being able to connect make sure that you did not skip the upstream gateway on the WAN.

* Also make sure that you configure the network adapters

## AD and Server Core
**make sure that you configure the network adapters**

Once your workstation and firewall are setup start the ad machine

Server Core will need different setup to get on the network

use command `sconfig` to enter the configuration menu
1. configure your network settings first
2. change the name of your machine (will require restart)

Once properly networked install AD and and a New forest with the following commands
1. `Install-WindowsFeature AD-Domain-Services -IncludeMangementTools`
2. `Install-ADDSForest -DomainName "noah.local"`
3. once completed you should be able to do `whoami` and see that you are on noah\administrator account

Now you can join the WKS01 to the domain

## Configure MGMT01

This system will allow us to manage the different services on our network such as AD and DNS
1. use `sconfig` to setup the networking and change the name similar to above
2. Reboot and login to the domain account not the local host
3. Install the following features

[picture]

Then add the AD server to the mgmt server core

Next domain user and adm accounts need to be created
Also Reverse lookup zone and records

Follow past lab instructions here: [Create Users and Add Records](https://github.com/CyPH3RSkULL5/TechNotes/wiki/LAB-2-Tech-Journal)

## Helpful commands

Queries the AD for computers `Get-ADComputer -Filter *`

Enumerates the Domain Users with specific name `GET-ADUser -filter 'Name -like "noah*"'` -Properties MemberOf

Print DNS Server `Get-DnsClientServerAddress`

Print DNS A Records `Get-DnsServerResourceRecord -ZoneName 'blank.local or reversezonename' -ComputerName ad01-noah -RRType 'A or PTR'`

I Look forward to learning more about how using a Mgmt server will make administrating these services easier. In addition, some network monitoring and possibly splunk.




