## Updating VyOS

`add system image <url to iso>`

## Configuring fw01

### Setting zones

`set zone-policy zone <WAN/DMZ/LAN> interface <interface #>`

### Setting FW up

**Do this twice for both ways**

`set firewall name <name> default-action drop`
`set firewall name <name> enable-default-log`

### Setting zone policy

**DO this for both as well**

`set zone-policy zone <zone name> from <other zone name> firewall name WAN-to-DMZ` /// This is opposite of the name so DMZ from WAN



