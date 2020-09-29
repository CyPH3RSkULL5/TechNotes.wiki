# Lab ADDS & Group Policy

### OU Structure Creation

In this lab we are creating an organizational unit called "SYS255"

1. Open Active Directory users and computers
2. right click yourname.local, select new, organizational Unit

create a sub one for accounts, computers, groups

***

### User Creation

add a user by right clicking the accounts OU, new, user

fill out the info for each user needed

***

### Group Policy Management

Right click the sys255 OU, create a GPO in this domain and link it here.

***

### Custom Desktop Group

Under computers, create a custom desktop group

Under the delegation tab, make sure domain computers have apply group policy set to deny.

***

## Creating a New Policy

1. Open Group Policy management
2. Find the Sys255 OU
3. Remove authenticated users from security filtering
4. right click the GPO and click edit
5. find the policy you would like to enforce

***

## Printing Group Policy Results
Use this command to print out the Group policy info. :`gpresult /r`

***

## Updating Group Policy

use the `gpupdate /force` command to make the computer grab the latest polices

***

## Printing the Entire Scope

`gpresult /scope computer /r`

***
# SYS255 Assessment Study Plan

To study for the assessment I plan on reviewing my tech journals and keeping them updated while I attempt to automate the entire setup of my environment. 
I have downloaded the isos for each of the VMs and have already started creation of a script to deploy and run all the necessary commands. At a minimum I should have my dhcp and firewall automated.

