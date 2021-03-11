## Introduction

In this lab we will install git and practice pushing files to a repo and pulling both on Linux and Windows. Before we get started make sure you have git installed on your machine.

Linux: yum install git / apt-install git

Windows: https://git-scm.com/download/win

***

### Acquiring a Repository

First on github.com create a repository under your account. After creation you should see a full link to the repo. We will use this to download the repo onto our machine

On Linux / Windows Bash terminal: git clone https://Your repo link

***

### Updating your Repo

`git add .` This adds all files in the directory to the files to be pushed

`git status` - Get the status o the branch, and see what files are to be added

`git config user.email` - Add the user profile to the config for ease of use

`git config user.name` - adds the username to the config for ease of use

`git commit` -m "comment for files to be uploaded here" - commits files to the push and adds a comment for this version

`git push` - uploads the files to the repo

### Git Pull

Git pull allows us to pull any new files down from our repo that we do not currently have. This allows us to update files on one computer and quickly download them on another.

`git pull` - pulls the any new files down.

***

## Hardening SSH

### Creating SSH keys
To create a key use the command: `ssh-keygen -t rsa -C "comment for key"`

This will generate a public/private rsa key pair. There are two ways to go about these keys, we can either name them and give them a password, or we can just press enter twice and leave them blank. If you do name your file make sure they both get put in the correct directory. For this lab we are going to leave the password blank. In reality you would want to put a password for security. After running this command we get two files. Our public key and our private key. 

On the Client system (the system you want to connect from) make sure you place both the keys in the directory: `/home/$theClientUser/.ssh`

***

### Permissions

There are two permissions we have to set. The ssh folder and all its children.

The ssh should have `chmod 700 ~/.ssh/`

The children of ssh should have: `chmod 600 ~/.ssh/*`

## Transferring the public key

There are a couple ways we can get our public key onto our destination or server machine.

### Github Copy
1. The first way is by using github. We can put the public key in our repo from earlier, push the file, pull the update, and copy the file to the appropriate directory.

### SCP Copy 
2. We can use scp. This is secure copy and it allows files to be copied to, from, or between different hosts. It uses ssh for data transfer and provides the same authentication and same level of security as ssh.

**Copy To**

`scp foobar.txt your_username@remotehost.edu:/some/remote/directory`

**Copy From**

`scp your_username@remotehost.edu:foobar.txt /some/local/directory` - Copy the file "foobar.txt" from a remote host to the local host


***

### SSH Copy ID

3. This command will copy our file to the directory and make our files for us. It is not perfect and can encounter many errors. Attempt the first two first manually. 

ssh-copy-id uses the SSH protocol to connect to the target host and upload the SSH user key. The command edits the authorized_keys file on the server. It creates the .ssh directory if it doesn't exist. It creates the authorized keys file if it doesn't exist. Effectively, ssh key copied to server.

It also checks if the key already exists on the server. Unless the -f option is given, each key is only added to the authorized keys file once.

It further ensures that the key files have appropriate permissions. Generally, the user's home directory or any file or directory containing keys files should not be writable by anyone else. Otherwise someone else could add new authorized keys for the user and gain access. Private key files should not be readable by anyone else.

**Send over the key **

`ssh-copy-id -i ~/.ssh/mykey user@host`

**SSH and test the key that was sent over**

`ssh -i ~/.ssh/mykey user@host`

***

## The authorized_key

The authorized key is a file that contains the public key of the client but stored on the server / destination. If you used SCP or Github we need to copy the .pub file to the authorized_key. 

`~/.ssh/youkey.pub >> ~/.ssh/authorized_keys`

**Check to make sure it worked**

`cat ~/ssh/authorized_keys`

Lastly make sure you change the permissions of the server / destination .ssh and .ssh/contents directory and children.

### Edit sshd_config

Finally lets go through and turn off password by ssh.

go to the file: `vim /etc/ssh/sshd_config`

if you are using vim press / and search for PasswordAuthentication yes. Uncomment this and turn it to no.

Make sure to restart the ssh and sshd services after!

***

### Troubleshooting SSH Issues

The server might not be configured to accept public key authentication. Make sure /etc/ssh/sshd_config on the server contains PubkeyAuthentication yes. Remember to restart the sshd process on the server.

Make sure the client allows public key authentication. Check that /etc/ssh/config includes PubkeyAuthentication yes.

**This is often times the culprit**

OpenSSH only allows a maximum of five keys to be tried authomatically. If you have more keys, you must specify which key to use using the -i option to ssh. If this is the issue and you don't want to use the -i create a config file that will be used as a priority

### Creating a SSH Key config

<img width="400" alt="chrome_xOMUmFfWZe" src="https://user-images.githubusercontent.com/36571775/110726363-3fa2e280-81e7-11eb-9bba-ae9c1f0d63de.png">

Set each value relative to your specifications

***

## Scripting in Linux
To create a file either use nano or touch or > to create a file with the .sh extension. We also have to change the permissions on the file to allow execute. This will allow us to run the script. 