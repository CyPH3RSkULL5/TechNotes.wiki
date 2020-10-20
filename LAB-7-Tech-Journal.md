# Apache Web Server Setup

## Networking info

Use the `nmtui` to setup networking on the centos7 system

- IP 10.0.5.4
- vSphere Network (SYS255-LAN-yourname) 
- hostname: web01-yourname
- create a named sudo user
- Default root password for web01 is Ch@mpl@1n!20

## [Disable root ssh login](https://github.com/CyPH3RSkULL5/SysAdmin1/wiki/Lab-4.1-Securing-SSH)

**Make sure you are in sshd not ssh**

1. cd into /etc/ssh/sshd_config
2. use vi and open the config
3. press `/` and type 'Permit' (its case sensitive) and it will find the line for PermitRootLogin
4. change this line to yes and remove the #

## Running Apache
1. Install the httpd package with: `yum install httpd`
2. Enable the service on start, and start the service: `systemctl enable httpd`

### Configuring Firewall Settings
1. Follow firewall settings from [Lab 4](https://github.com/CyPH3RSkULL5/SysAdmin1/wiki/LAB-4-Tech-Journal) but make the httpd service permanent
2. Add this command as well to allow the ports through also: `firewall-cmd --permanent --add-port=80/tcp`
3. Then list your firewall settings with `firewall-cmd --list-all` to check config

### Editing the static apache page

![Static apache](https://user-images.githubusercontent.com/36571775/96621017-1a641500-12d6-11eb-95ec-c0117fee85e8.png)

cd to /var/www/html/ and create a file called index.html: `vi index.html`

basic html header

`<header>`

     <p> MY EXAMPLE HEADER </p>`

`</header>`

![HEaderResult](https://user-images.githubusercontent.com/36571775/96620894-002a3700-12d6-11eb-99a8-895d5665aafe.png)

### Installing PHP
`Yum install php`

create another file in the html directory `vi index.php`

![phpscriptresult](https://user-images.githubusercontent.com/36571775/96620994-120bda00-12d6-11eb-93a0-55b18d958c75.png)

### Next Follow the Domain Join Journal To join the Linux computer to the domain

[Linux Domain Join Journal](https://github.com/CyPH3RSkULL5/SysAdmin1/wiki/Linux-Domain-Join)






