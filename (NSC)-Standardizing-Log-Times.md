## Standardizing Time

On many boxes, time is not recorded consistently across all of the systems. In addition, none of the systems record the time zone in their syslog entry.

### Useful commands

`date` - Prints the date and Time zone

## Configuration

On your boxes you need to enable a certain config in the `/etc/rsyslog.conf` file.

**If you are using vim, you can use `/` to quick search.**

You are looking for $ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat

Next, you want to restart the syslog service since you updated the config. 

`sudo systemctl restart rsyslog`

to check that the change worked use the following method.

```bash
logger -t test whattimeisit
sudo cat /var/log/syslog | grep whattimeisit
```

## Reflection

This lab went very smoothly with no issues.