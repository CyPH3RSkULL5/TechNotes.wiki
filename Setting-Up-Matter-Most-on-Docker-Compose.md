### Pre-Reqs:

1. Docker Composed Installed and Setup
2. Multiple networked machines (Linux / Windows)

## Mattermost Setup on Ubuntu

1. Install git if it is not previously installed `sudo apt-get install git`
2. git clone the mattermost docker file from github `git clone https://github.com/mattermost/mattermost-docker.git`
3. cd into the mattermost-docker directory `cd mattermost-docker`
4. Build the docker container `docker-compose build`
5. Lets create a couple new directories for mattermost to store its files once it runs 
`mkdir -pv ./volumes/app/mattermost/{data,logs,config,plugins,client-plugins}` 
**Include the curly braces**
6. Next lets chown the mattermost directory that was made in the folders we just made `sudo chown -R 1000:1000 ./volumes/app/mattermost/`
7. Almost done. one of the last steps is to chmod the volumes folder as the config.json file cannot be created without the correct permissions. Without this you will recive a bad gateway request. `chmod -R 777 volumes/`
8.Lastly we need to start the docker container `docker-compose up -d`

## Using Mattermost
In Mattermost you can create a user and join different work spaces. This is done when you first create your account or get invited to a workspace by a person. 

[screeny]

within the interface admins can create public and private channels that all and only some people can see.

[screeny]

In addtion to channels, Mattermost also has direct messaging features.