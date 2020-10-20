![LEGOGUY](https://user-images.githubusercontent.com/36571775/96617890-32399a00-12d2-11eb-9c5d-bcfee407652e.png)

In this lab we had to setup a new DHCP server cause the insider threat, Bob, broke our old DCHP server.

# How To setup a Windows Based DHCP server

Step by Step Guide:

***

## Step 1. Server Manager add Roles and Features

The first step is to open server manager.

In the top right click Manager --> then Add Roles and features

![addroles](https://user-images.githubusercontent.com/36571775/96617711-edadfe80-12d1-11eb-98f4-f2b97e3bab4c.png)

***

## Step 2. Wizard Config

1. Installation type : Role-based or feature based installation
2. Server Selection : Select your server (in the case of this lab pick ad02)
3. Server Roles: Choose DHCP server
4. Add Features: DHCP Server
5. Confirm Instillation selections and click **install**

***

## Step 3. Post Deployment Config

DHCP should now appear on the left side of the screen

![dhcp on side](https://user-images.githubusercontent.com/36571775/96617780-07e7dc80-12d2-11eb-8e05-a359302fc3c6.png)

Click the yellow triangle in the top right and activate the dhcp service

- A new window with the title **“All Server Task Details and Notifications”** will come up. 

- Below it, you will see **“Post-deployment Configuration”** line. 

- Click on “**Complete DHCP Configuration”** at the end of that line as shown below. 

- An installation wizard will come up. Click “Next“

### How to choose your settings:

**On this page of the Wizard, you are presented with three options. **

- You can proceed with the Administrator’s credentials, an alternate user’s credentials and also AD Authorization. 

- If your server is standalone and is not in any Active Directory Domain, then choose “Skip AD authorization” radio. 

- If it is then you will use the credentials as recorded in your AD. After you make the decision that befits your environment, click “Commit“. 

Let it finish its thing and if is successful, delightfully click on “Close“.

***

## Step 4. Configuring DHCP

Go back to Server Manager, click on **“Tools”** and choose **“DHCP“.** This will open DHCP Configuration Window as shown below.

![dhcp tool window](https://user-images.githubusercontent.com/36571775/96617803-13d39e80-12d2-11eb-934a-fd514d68a2e7.png)

On the left pane of the window, click the drop-down as shown above and right-click **“IPv4”** then choose **“New Scope“**. 

![new scope](https://user-images.githubusercontent.com/36571775/96617823-1c2bd980-12d2-11eb-838c-ca6a2a77bd25.png)

A new scope wizard window will pop-up as shown below. Click **“Next“**

***

### New Scope Wizard
1. Put in a name and Description of this new scope and hit **“Next“**
2. Input your start and And IPs, Length and Subnet Mask than hit **“Next“**
3. Lease duration is the time DHCP Server will give a specific computer or client an IP before changing it or giving it another one when it logs-in again. Set yours and hit **“Next“**.
4. Input the Default Gateway, put in the Default Gateway that the clients will be assigned during lease time. Type it in and click **“Add”** beside it. After that, hit **“Next”**
5. Progress through the rest of the menu then click Activate Scope

# Configure DHCP Client on Windows
1. On your client Machine navigate to the internet protocol version 4 properties set to as shown

![ipv4 config](https://user-images.githubusercontent.com/36571775/96617857-25b54180-12d2-11eb-9a66-4d25a45f0909.png)

2. In command prompt type `ipconfig /renew` to ask for a new DHCP address




