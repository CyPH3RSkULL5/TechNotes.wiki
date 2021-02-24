# Login to Amazon AWS From the link you receive in you email

[shreenshot]

# Setup EC2 Instance

[srecasd]

Go to launch instance and pick the version image you want

[screen]
Go through the setup manually. 

* You will need to download you ssh key if you download a linux system. Save this or else you wont be able to get back in.

You will eventually be directed to a page like this

[screen]

You need to change the permissions on the .pem file. You can either put it on a Linux machine and chmod 600 it or right click on windows, security, and change the privileges of the file.

to connect do `ssh ec2-user@[machines ipv4] -i /[filepath to .pem file]`

## Windows Server Instance
1. Follow the instance setup as before however make sure to click the same security group
2. We are going to have to add the rdp port to the firewall inbound list

click the instance id -> Security -> Click the Security Group -> Inbound Rules -> Edit Inbound Rule - Add Rule

Click Rdp from dropdown. You are good

### Connect via RDP

To connect pull up rdp on windows, put in your instances public ip, click more choices, copy over administrator and pass, hit connect.


## EC2 Firewalling

The previous process of adding the rdp port can be done for other services as well such as port 80, 443, etc. 

