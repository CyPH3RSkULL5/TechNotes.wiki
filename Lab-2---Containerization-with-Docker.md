### Prereqs

- Configure your static IP address
- Update your hostname

## First Install Docker

Docker is an application that simplifies the process of managing application processes in containers. Containers let you run your applications in resource-isolated processes. They’re similar to virtual machines, but containers are more portable, more resource-friendly, and more dependent on the host operating system.

### Docker Pre Reqs

- non-root sudo user

### Installation Steps

1. First, update your existing list of packages:

`sudo apt update`
 
2. Next, install a few prerequisite packages which let apt use packages over HTTPS:

`sudo apt install apt-transport-https ca-certificates curl software-properties-common`
 
3. Then add the GPG key for the official Docker repository to your system:

`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`
 
4. Add the Docker repository to APT sources:

`sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"`
 
5. Next, update the package database with the Docker packages from the newly added repo:

`sudo apt update`