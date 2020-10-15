# Server Core / Remote Administrator

**This lab is build off of existing lab framework of pas weeks**

***

**Network Sttings**

hostname = FS01-student.name

Domain = yourdomain.local (FQDN = fs01.yourdomain.local)
ip = 10.0.5.8

netmask = 255.255.255.0

gateway = 10.0.5.2

dns = 10.0.5.6

***

Setting up the File System machine (FS01-yourname)


1. Setup Local admin user and password
2. Set the Network settings by using the command: `sconfig`
3. After you change the server name, join the system to your domain

***


**Installing RSAT to manage Active Directory (Remote Server Administration Tools Feature)

![addserver](https://user-images.githubusercontent.com/36571775/95923273-21919d00-0d83-11eb-8d62-eadbce379008.png)

![Featurepic](https://user-images.githubusercontent.com/36571775/95923298-30784f80-0d83-11eb-8bdf-9684254c31fa.png)

Use this command to open the firewall on the file server

`netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes`

## Creating a New Share

1. Choose the SMB Quick Share option.
2. Choose the fs01 server, and leave the Select by volume options alone.
3. Name the Share (this will be the name of the folder)
4. Assign the Sales User Group Created eaeerlier with full control and remove "everyone access to Share"


***

## "Group Policy Rule for Mapping a Network Drive"

1. Open Group Policy Management
2. Navigate to the SYS255 Folder
3. Create new GPO in this domain, and Link it here.
4. Name it
5. Edit the GPO and navigate to User configuration -> Preferences -> Windows Settings -> Drive Maps
6. Now right click, new, mapped drive.

New Drive Properties Settings

![New Drive properties](https://user-images.githubusercontent.com/36571775/95923306-379f5d80-0d83-11eb-8bb6-8f0e2b2ee996.png)

Action: Create
Location: [\\networkshare\name]

Reconnect: Checked

Label As: This is what the drive will be named when on each computer

Drive Letter: Any

### Common Tab
Run in Logged-on user's security context (user policy option) : Enabled
Item Level Targeting : Enabled

### Targeting
1. Create a New Item
2. Security Group
3. User In Group
4. Click Ellipses and type Sales Users

**Make sure that the in security filtering it has authenticated users and Sales users**

Use `gpupdate` and `gpresult /r` to double check everything is applied and for errors
