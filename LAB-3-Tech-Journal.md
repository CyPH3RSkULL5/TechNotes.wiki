# Lab 03 Linux Configuration

***

Use this command to look at the network interfaces
`ifconfig`

***

## The ens192 network adapter needs to be configured

```diff
- DO ONE OR THE OTHER OR ELSE EVERYTHING BREAKS
- the script will overwrite anything done by the wizard
```

`cd /etc/sysconfig/network-scripts`

`nano ifcfg-ens192`

***

Alternative method
`nmtui`

Use to configure network card and change hostname

***

Make sure you restart the networking service after the settings are updated

`systemctl restart network`

***

## Adding a user

`useradd "Name"`

`passwd "Name"`

### Add the user to the admin role

`usermod -aG wheel "Name"`

***
## SSH from wks01

We can actually remote into the dhcp machine from the windows machines by using ssh

Powershell

`ssh noah@dhcp01-noah`

***
# Additional Linux Commands

`pwd` - prints the working directory

`whoami` - prints the hostname of the machine

`history | head -n 10` - prints the last 10 successful commands executed

`history -c` - will clear the .bash_history 


