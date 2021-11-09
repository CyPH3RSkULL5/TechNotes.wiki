# ACL Info

Cisco ACLs are characterized by single or multiple permit/deny statements. The purpose is to filter inbound or outbound packets on a selected network interface. There are a variety of ACL types that are deployed based on requirements. Only two ACLs are permitted on a Cisco interface per protocol. That would include for instance a single IP ACL applied inbound and single IP ACL applied outbound.

# Setting up ACLs

### Standard ACL

[num] = 1-99 = Standard, 100-200 = Extended

`access-list [num] deny/permit host 172.33.1.1 / network address + wild card`        
`access-list [num] permit any any`

use ? to see what command should be put next

### Extended ACL

`access-list 100 deny ip host 192.168.1.1(souce) host 192.168.3.1 (Destination)`          
`access-list 100 permit ip any any` (Allows anything else through the rule)

### Naming ACLs

`ip access-list standard/extended [name]`

**You have to reference this every time to edit the rules**

### Applying ACL's to Interfaces

`if [interface]`

`ip access-group [name] in/out`

***

## References

[General ACL overview w/ Commands](https://community.cisco.com/t5/networking-documents/access-control-lists-acl-explained/ta-p/4182349)

[Standard ACL Tutorial Video](https://www.youtube.com/watch?v=4PPUvRj2PvM&ab_channel=danscourses)

[Extended ACL Tutorial Video](https://www.youtube.com/watch?v=epYxuBI0fK0&ab_channel=CBTNuggets)