## Setting up RIP

`set protocols rip interface <interface>`

`set protocols rip network <network/prefix>`

**For testing**

Use python

`python3 -m http.server`

### Add rule so management system can access WAN

rip needs to talk to the firewalls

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

### Debugging firewalls

You can grep for traffic results using. This will give you the errors being thrown.

`tail /var/log/messages | grep WAN`

## Allowing Traffic

`set firewall name <name> rule <10 or other #> action accept`

`set firewall name <name> rule <10 or other #> destination address <ip address for box you want access too>` 

`set firewall name <name> rule <10 or other #> destination port <80/whatevrr port>`

`set firewall name <name> rule <10 or other #> protocol <tcp / udp>`

`set firewall name <name> rule <10 or other #> description "put desc here"`

### Allowing Connections back

`set firewall name <name> rule <rule # most likely 1> state established enabled` // This gets set on the first connection.

### Reflection

During This lab we moved around and reconfigured a lot of different systems. One thing I had a bit of an issue with is the state established enabled. I ended up flipping the way you are supposed to set this up. Other than that I had little no trouble with this lab. 
