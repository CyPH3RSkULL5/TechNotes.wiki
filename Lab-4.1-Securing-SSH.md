# Securing SSH

## Edit the SSH config

`sudo vim /etc/ssh/sshd_config`

use `/` to filter and search

search for `/Permit`

change `#PermitRootLogin yes` to `PermitRootLogin no`

`Esc :wq` to save and quit

### restart ssh service

`service sshd restart`

