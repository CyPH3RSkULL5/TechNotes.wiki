# Setting up ACLs

### Standard ACL

[num] = 1-99 = Standard, 100-200 = Extended

`access-list [num] deny/permit host 172.33.1.1 / network address + wild card`        
`access-list [num] permit any any`

use ? to see what command should be put next

### Extended ACL

access-list 100 deny ip host 192.168.1.1 host 192.168.3.1           
access-list 100 permit ip any any  

### Naming ACLs

`ip access-list standard/extended [name]`

**You have to reference this every time to edit the rules**

***

## References

[General ACL overview w/ Commands](https://community.cisco.com/t5/networking-documents/access-control-lists-acl-explained/ta-p/4182349)