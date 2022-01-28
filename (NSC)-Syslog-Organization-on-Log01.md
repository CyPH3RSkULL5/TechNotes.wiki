## Prepping Vyos

***

### Changing the default password

```
set system login user [username] authentication plaintext-password [password]
commit
save
```

***

### Creating an SSH Keypair

follow this past guide I made: [SSH Keypair Tutorial](https://github.com/CyPH3RSkULL5/TechNotes/wiki/Git-&-Linux-SSH)

***

## Log Organization

Comment the UDP/TCP syslog settings under `/etc/rsyslog.conf`

Perform a wget on the [class file](https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf) to get the new config.

******* **You need to be in the correct directory or else the file will have the wrong label and not be recognized.**

The directory should be /etc/rsyslog.d/

#Helpful Stuff

you can use `ls -lZ` to look at the label of a file. If the label is wrong it wont even be considered by rsyslog. 
This happens if you pull a config into the incorrect directory then move it.

You can check if this is happening by using the command `cat /var/log/audit/audit.log | grep [filename]`

## Logging Authorization Events

on web01 make a change to the config file and add the following section `/etc/rsyslog.d/sec350.conf`

add - `authpriv.* @[IP]`

to test we need to make an authentication error. You can do this by m/essing up an ssh login.

you can view the failed entry in the /var/log/remote-syslog/[computer with authentication issue]