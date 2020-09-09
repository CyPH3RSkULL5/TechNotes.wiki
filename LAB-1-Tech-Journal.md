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

### **PfSense Configuration**

WAN network adapter should match the em0 MAC address.

LAN should match the em1 MAC address / Network adapter

![pfsenseconfig](https://user-images.githubusercontent.com/36571775/92543690-24482200-f21a-11ea-9707-7aa357761995.png)

_Note_
* Do not configure VLANs now
* The WAN interface name should be changed to em0
* The LAN interface name should be changed to em1
* If prompted for an optional interface, just select <ENTER>



