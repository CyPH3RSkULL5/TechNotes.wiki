# DNS + ADDS Role

If you are working in VMware, make sure you edit the vm settings and change the network adapter to the LAN

![netsettings](https://user-images.githubusercontent.com/36571775/92981364-7e89f280-f467-11ea-91dc-94e0a2f761c3.png)

***

## Windows Server Manager
Make sure you set your 
* IP Address
* Netmask
* Gateway (the firewall set up from last lab)
* DNS server

Set the Active Directory DNS machines computer name to ad01-yourname (stay consistant with either just first and or last name)

### Powershell Network Testing
`whoami` - whoami prints out the computer hostname

`ping website/ipaddr` pings the address provided

### Installing ADDS

Add Roles and Features --> Continue Through Until you have the option to install **Active Directory Domain Services**

Finish the setup wizard and wait the timer for the installation to finish.

### Configure Sever to be Primary Domain Controller

Click the yellow triangle and click `promote this server to a domain controller`

* Create a new forest with **yourname.local**

**NOTE COMPUTER WILL REBOOT**

## DNS
To get to the DNS settings 
1. Click DNS on the left 
2. Right click and go to DNS manager

### Setting Up the Forward Lookup Zone

Locate the forward lookup zone folder
1. Right click and make a new host(A or AAAA)

For the lab we created an (A) role for the firewall

*Use the PTR record for fast reverse DNS creation

* _There must be a reverse DNS zone for the PTR to be created_

* _If The settings do not show up in either zone click the refresh button at the top_

## Adding AD users (non-joined computers)
right click folder --> Wew --> User --> Fill out wizard

* make sure you make a admin account

_When I did the lab I could find where to put the -adm. Make sure to put it in the user logon name or else it will error when you try and make your normal account_

* Once the user is created add it to the **Domain Admins** group

## Joining a Computer to the Domain

Open wks01
1. Open Control Panel
2. System and Security
3. System
4. System properties --> change domain and workgroup --> check domain --> use your -adm creds made and login

## General Issues Occurred In Labs
During this lab I encountered a couple issues. The biggest one occurred when creating my forward and reverse lookup table for the fw01. Turns out if stuff doesnt show up you just have to click the refresh button. Later on when I created my user creds I forgot the -adm so i couldn't make my basic user. it goes in the namespace section. Other than those two issues not many other issues other than understanding terms and learning the software everything else went smoothly.