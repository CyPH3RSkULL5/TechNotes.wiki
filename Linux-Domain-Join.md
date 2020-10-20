## Joining the Linux Machine To the Domain
Install Realmd: `sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd`

To join the domain use this command and sub out necessary spots: 
`realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local realm list`

**Now you can ssh with domain creds into the machine**

`ssh domainUsername@noah.local@web01-noah`

Password will be the **domainUser** password

