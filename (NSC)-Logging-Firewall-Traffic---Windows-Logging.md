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

1. Setup AD + DNS: [AD + DNS Setup Tutorial](https://github.com/CyPH3RSkULL5/TechNotes/wiki/LAB-2-AD---DNS)

2. Now we can navigate to Graylog with DNS vs IP.

3. Now we are going to add the winlogbeat to the graylog input.

- Create new input select beat and input similar settings as the last time.

4. Add a new sidecar under the system menu and create a new token. Save the token to configure the download later.

create a new directory 
get file `wget https://github.com/Graylog2/collector-sidecar/releases/download/1.1.0/graylog_sidecar_installer_1.1.0-1.exe -o sideCar.exe`

run `./sidecar.exe /S -SERVERURL=http://log01:9000/api -APITOKEN=yourapitoken`

### Registering and Starting the Service

`cd 'C:\Program Files\Graylog\sidecar\'`
`./graylog-sidecar.exe -service install`
`./graylog-sidecar.exe -service start`

### Setup Collector info

```
# Needed for Graylog
fields_under_root: true
fields.collector_node_id: ${sidecar.nodeName}
fields.gl2_source_collector: ${sidecar.nodeId}

output.logstash:
   hosts: ["log01:5044"]
path:
  data: C:\Program Files\Graylog\sidecar\cache\winlogbeat\data
  logs: C:\Program Files\Graylog\sidecar\logs
tags:
 - windows
winlogbeat:
  event_logs:
   - name: Security
```

**Make sure you check the winlogbeat form**

## Reflection

This lab went very smoothly except for the NTP section. My firewalls and graylog had none of the packets. Because of this I rebuilt all my firewalls twice. Somehow without setting up the firewall rule my NTP traffic still makes it way though. For lab 5.2, the location of some of the menus through me for a loop due to the legacy collector option versus a hidden menu under sidecar. Surprisingly enough, DNS worked flawlessly first try.
