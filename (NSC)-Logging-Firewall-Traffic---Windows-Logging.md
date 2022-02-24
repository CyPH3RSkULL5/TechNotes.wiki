# Net Map
<img width="361" alt="netmap" src="https://user-images.githubusercontent.com/36571775/155541858-60217ead-54d3-46a9-a9f6-7aecea9e98a6.PNG">

##fw 01 logging

```Bash
to test use `logger -n 172.16.200.10 -P 1514 testfromfw01 message in a bottle`

add set system host facility kern level debug

add set system host format octet-counted

add set system host port 1514

exit

sudo systemctl restart rsyslog

```

**Add RDP firewall rules**

**Add SSH to firewall rules**

### NTP

If you have NTP packets that are getting denied you need to add firewall rules for the DMZ to WAN.

you can test with the command `sudo chronyc sources`

## Windows Logging

1. Setup AD [AD + DNS Setup Tutorial](https://github.com/CyPH3RSkULL5/TechNotes/wiki/LAB-2-AD---DNS)
