### Prereqs

- Configure your static IP address
- Update your hostname

### Network config using netplan
To configure netplan, save configuration files under /etc/netplan/ with a .yaml extension (e.g. /etc/netplan/config.yaml), then run sudo netplan apply. This command parses and applies the configuration to the system. 

Your config should look like this with the necessary modifications

<img width="619" alt="chrome_d5uEW6Ht58" src="https://user-images.githubusercontent.com/36571775/109910601-7f614b80-7c76-11eb-89ad-5602e0d3cb0d.png">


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
6. Make sure you are about to install from the Docker repo instead of the default Ubuntu repo:
`apt-cache policy docker-ce`
7. Finally, install Docker:
`sudo apt install docker-ce`
8. Docker should now be installed, the daemon started, and the process enabled to start on boot. Check that it’s running:
`sudo systemctl status docker`
### Executing Docker Wihtout Sudo

By default, the docker command can only be run the root user or by a user in the docker group, which is automatically created during Docker’s installation process. If you attempt to run the docker command without prefixing it with sudo or without being in the docker group, you’ll get an output like this:

***

`Output`

`docker: Cannot connect to the Docker daemon. Is the docker daemon running on this host?.`

`See 'docker run --help'.`

***

1. If you want to avoid typing sudo whenever you run the docker command, add your username to the docker group:
`sudo usermod -aG docker ${USER}`
2. To apply the new group membership, log out of the server and back in, or type the following:
`su - ${USER}`
3. Confirm the user was added
`id -nG`
4. If you need to add a user to the docker group that you’re not logged in as, declare that username explicitly using:
`sudo usermod -aG docker username`

### Test Docker
Lets now do a quick test to make sure everything is installed and working correctly

`docker run hello-world`

<img width="448" alt="chrome_S2mPKZ9di6" src="https://user-images.githubusercontent.com/36571775/109908377-2abbd180-7c72-11eb-805f-bc0b7d68bd3e.png">

## Install Docker Compose



To get the docker version use command: `docker-compose --version`

## Docker Arch Linux Container

The following command will download the 1.27.4 release and save the executable file at /usr/local/bin/docker-compose, which will make this software globally accessible as docker-compose:

`sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`

Next, set the correct permissions so that the docker-compose command is executable:

sudo chmod +x /usr/local/bin/docker-compose

## Docker Web Application

1. docker run -d -P training/webapp python app.py

### Docker Networking

`docker-compose ps`

## Dockerized Wordpress

Resource: https://docs.docker.com/compose/wordpress/

1. Create a directory for wordpress `mkdir my_wordpress`
2. Create the docker-compose.yml file
3. use yml config from source
4. build the project `docker-compose up -d`
5. navigate to the ip address of your machine or use hostname if dns is setup.
