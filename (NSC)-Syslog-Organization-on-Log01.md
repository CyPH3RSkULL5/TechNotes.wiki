
#Helpful Stuff

you can use `ls -lZ` to look at the label of a file. If the label is wrong it wont even be considered by rsyslog. 
This happens if you pull a config into the incorrect directory then move it.

You can check if this is happening by using the command `cat /var/log/audit/audit.log | grep [filename]