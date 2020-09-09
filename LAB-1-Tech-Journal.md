# Virtual Firewall and Windows 10 Configuration

**Pro tip Draw out Network architecture**

![map](https://user-images.githubusercontent.com/36571775/92543494-a08e3580-f219-11ea-9a97-d0014cdcd545.png)


***


### **SYSTEMS NOMENCLATURE**

Fw01 = Pfsense = firewall

_The PfSense firewall will provide routing services between a Local Area Network and Wide Area Network in your VSphere environment._

Wks01 = Workstation

Dhcp01 = DHCP server

Ad01 = Active Directory

***

### **VMware Settings**

To edit vmware settings right click the vm, click edit settings, then configure your desired setting
Our interfaces should be assigned in the same order as they appeared in our VMWare configuration, namely the WAN should be associated with the first interface and the LAN should be associated with the second interface. 

***

### **PfSense Configuration**

WAN network adapter should match the em0 MAC address.

LAN should match the em1 MAC address / Network adapter

![pfsenseconfig](https://user-images.githubusercontent.com/36571775/92543690-24482200-f21a-11ea-9707-7aa357761995.png)

_Note_
* Do not configure VLANs now
* The WAN interface name should be changed to em0
* The LAN interface name should be changed to em1
* If prompted for an optional interface, just select <ENTER>

**Check**

![check](https://user-images.githubusercontent.com/36571775/92543832-75f0ac80-f21a-11ea-920d-7a3dfeea99af.png)

***

### **Interface IP Address Setup**

![interface ip setip](https://user-images.githubusercontent.com/36571775/92543930-a89aa500-f21a-11ea-9505-9028ee20ebf3.png)

*Change computer name to desired
Windows 10 - wks01

**Creating a super user admin account**
* Go to lusrmgr.msc
* Add -loc to the end
* Add a new user with a password
* right click user, properties, member of, add your system name\administrators and click check name to verify

**Check**

![check2](https://user-images.githubusercontent.com/36571775/92544111-134be080-f21b-11ea-8e19-275d3d087dcf.png)

***

### **Setting IP and DNS**

* Open network configuration items
* Right click network at bottom, open network settings, change adapter settings, right click, properties, navigate to internet protocol version 4, input desired values

***

### **How to check if PfSense GUI networking is setup correctly**

Open terminal
* `Select 8`
* Type `ping -c 1 champlain.edu`
Wait for response

***

### **Example of Basic Commands**

![comamdnsd](https://user-images.githubusercontent.com/36571775/92544337-a84ed980-f21b-11ea-9b13-7e07f93a37c3.png)


***

**Difficulties and solutions in the lab**

Changing Hostname of computer is just the pc name

* Just change the name of the computer

Be on the correct user when changing users permissions

* Double check the user

Typo in first page of instructions

