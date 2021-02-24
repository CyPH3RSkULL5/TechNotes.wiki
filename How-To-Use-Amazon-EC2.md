### Login to Amazon AWS From the link you receive in you email

<img width="292" alt="chrome_f0hUYgymYn" src="https://user-images.githubusercontent.com/36571775/109075519-3eda5e80-76c7-11eb-8653-f5c132e761d4.png">

# Setup EC2 Instance

<img width="139" alt="chrome_qf7tINpmOp" src="https://user-images.githubusercontent.com/36571775/109075514-3d109b00-76c7-11eb-9570-928fc8bb5416.png">

Go to launch instance and pick the version image you want

<img width="286" alt="chrome_l5lJm04WtI" src="https://user-images.githubusercontent.com/36571775/109075508-3b46d780-76c7-11eb-80a8-f0caa1ae90a8.png">

Go through the setup manually. 

* You will need to download you ssh key if you download a linux system. Save this or else you wont be able to get back in.

You will eventually be directed to a page like this

<img width="270" alt="chrome_aElVsviwo6" src="https://user-images.githubusercontent.com/36571775/109075501-397d1400-76c7-11eb-9d39-02e7e5442269.png">

<img width="646" alt="chrome_VN9ox2suAC" src="https://user-images.githubusercontent.com/36571775/109075496-37b35080-76c7-11eb-81be-257b51f6794d.png">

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

