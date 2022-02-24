##fw 01 logging

```Bash
to test use `logger -n 172.16.200.10 -P 1514 testfromfw01 message in a bottle`

add set system host facility kern level debug

add set system host format octet-counted

add set system host port 1514

exit

sudo systemctl restart rsyslog
```

