## Setting up Syslog

Step 1. Setup firewall rules. Syslog uses TCP and UDP ports 514

[Firewall Guide](https://github.com/CyPH3RSkULL5/TechNotes/wiki/LAB-7-Tech-Journal)

***

Step 2. Configure Config File

Open the rsyslog.conf file on the log01 machine. UnComment the two sections

`Provides UDP/TCP syslog reception`

***

Step 3. Verify with netstat

run the netstat command to check for port 514 listening

`netstat -tupan : grep 514`

***

Step 4. rsyslog on the client

Create a file under /etc/rsyslog.d/sec350.conf 

inside the file put `user.notice @172.16.50.5` //or the address you are connecting to

***

Step 5. Test the connectin

from web01 (client) use the logger to send a mesage

`logger -t test [Message]`

to view on log01

`sudo tail /var/log/messages`