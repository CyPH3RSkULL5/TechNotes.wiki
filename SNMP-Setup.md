# SNMP Setup

This lab shows how to setup and configure SNMP on a firewall, web server, and active directory.
For this lab we have a linux system called nmon01. (A centOS7)

### Prerequisites:

  - Network web01 with an IP of 10.0.5.200, give it a hostname, and add a named sudo user called "yourname"
  - Make sure you have DNS Entries on ad01, web01, and fw01

[Linux User Setup and SSH](https://github.com/CyPH3RSkULL5/TechNotes/wiki/LAB-3-Tech-Journal)

### Firewall SNMP Setup

1. Navigate to the IP of your firewall (10.0.5.2)
2. Click the services tab at the top and click SNMP
3. Check these boxes
<img width="315" alt="chrome_0COY3duVLl" src="https://user-images.githubusercontent.com/36571775/107311472-680ab600-6a5c-11eb-8cd0-32e490617a52.png">

4. Click the Circle arrow in the corner

### Configure nmon01

Use this guide to make a user and setup the networking on nmon01

[Linux User Setup and SSH](https://github.com/CyPH3RSkULL5/TechNotes/wiki/LAB-3-Tech-Journal)

## Install and test SNMP on nmon01

`sudo yum install net-snmp-utils`

Test the service with this command

`snmpwalk -Os -c SYS265 -v2c fw01-noah system`

## Installing SNMPD on a web server

sudo yum install net-snmp-utils net-snmp

edit the config and put this:

<img width="238" alt="chrome_bdI39wadnj" src="https://user-images.githubusercontent.com/36571775/107311602-9daf9f00-6a5c-11eb-8d73-85b5c4acb41e.png">

Test with this command from nmon01
`snmpwalk -Os -c SYS265 -v2c web01-noah system`

***

To clear a file in vim use these commands:

`ESC`
`GG`
`dG`

***

## Install the service on AD

1. on mgmnt01 go to the ad server
2. click add roll and feature
3. Click SNMP service

***

1. on MGMT01 install the feature SNMP-tools

* you have to enable remote management on AD01

2. Establish a PowerShell connection to the AD machine
3. Type this command to fix the firewall: `Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True`

# SNMP Service Security Properties on AD

Open Computer Management
Under Service and Applications --> click services --> and find the SNMP Service

Go into properties and under the security tab

Add your nmon the the bottom panel and the community to the top. As seen here:

<img width="312" alt="chrome_oon1dgoJrN" src="https://user-images.githubusercontent.com/36571775/107311713-d2bbf180-6a5c-11eb-86d8-972a9b3ef846.png">

* make sure to restart to the SNMP service on the machine

### Capturing packets on web01 from nmon01

use the command `sudo tcpdump -i ens192 port 161 -c10 -AAA`

Use the command on nmon01 from before to get the logs to appear: `snmpwalk -Os -c SYS265 -v2c web01-noah system`

Congrats you are finished! 