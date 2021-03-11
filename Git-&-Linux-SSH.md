## Introduction

In this lab we will install git and practice pushing files to a repo and pulling both on Linux and Windows. Before we get started make sure you have git installed on your machine.

Linux: yum install git / apt-install git

Windows: https://git-scm.com/download/win

### Acquiring a Repository

First on github.com create a repository under your account. After creation you should see a full link to the repo. We will use this to download the repo onto our machine

On Linux / Windows Bash terminal: git clone https://Your repo link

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


## Scripting in Linux
To create a file either use nano or touch or > to create a file with the .sh extension. We also have to change the permissions on the file to allow execute. This will allow us to run the script. 