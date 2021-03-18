## Installing Ansible

run command `sudo apt install ansible sshpass python3-paramiko`

Check the version by using command `ansible --version`


Create a config file in the /etc/sudoers directly, it is far easier to script the addition of a file to /etc/sudoers.d.  The following line allows the deployer sudo user to elevate without a password.

Generate a RSA keypair [Tutorial](https://github.com/CyPH3RSkULL5/TechNotes/wiki/Git-&-Linux-SSH)

Use SSH-Copy-ID [Tutorial](https://github.com/CyPH3RSkULL5/TechNotes/wiki/Git-&-Linux-SSH)

## Setup Ansible

make a directory for ansible under the ~/ directory. Then cd into the directory and create a inventory.txt file. Here you can put any hostnames you want to deploy any ansible stuff to. 

We can test our setup by using the command: `ansible all -m ping -i inventory.txt` The ping command can be switched out for other operating system commands as well.

## WebMin Setup and Install

download the WebMin package `ansible galaxy install semuadmin.webmin -p roles/`

Create the yml playbook for webmin. Use the following config

<img width="400" alt="chrome_v5oMu8cYk0" src="https://user-images.githubusercontent.com/36571775/111679408-9fa51480-87f7-11eb-81b6-ac26867a425d.png">

run the playbook `ansible-playbook -i inventory.txt roles/webmin.yml`

## YOU NEED TO RELOAD THE FIREWALLS ON THE MACHINES FOR THE HTTP SITE TO LOAD

on the installed hosts go to `http://hostname:10000`

## OpenSSH on Mgmt01

make sure ssh is installed: 

```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'`
```

Make sure to set Powershell as the Default Shell for SSH

```
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true

New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```

## MAKE SURE YOU SYSTEM TIME, FIREWALLS, AND DNS IS WORKING PROPERLY AND IS CORRECTLY CONFIGURED

***

## SSH into your windows boxes

ssh windowsAccount@domain.local@ip||fdqn

### add more tags and configs to inventory.txt



ansible windows -i inventory.txt -m win_ping -u user@domain.local --ask-pass

if you get an error you have to accept the key and connect or create a config file.

touch ansible.cfg

```
[defaults]
host_key_checking = false
```

run the playbook again and errors should subside

## Win_Chocolatey 

create the windows_software.yml

<img width="400" alt="chrome_hvKytBQBpl" src="https://user-images.githubusercontent.com/36571775/111678748-ffe78680-87f6-11eb-903b-ec218b1f8c70.png">

`ansible-playbook -i inventory.txt roles/windows_software.yml -u user@domain.local --ask-pass`

if you have errors in the chocolatey installation run the command from this website

`https://chocolatey.org/install` you might also have to clear the chocolaty data from c:Appdata



