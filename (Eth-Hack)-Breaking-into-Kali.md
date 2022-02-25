## Single User hack

If you ever get locked out of your box and you have physical access you can use this guide to change the password.

first send a ctrl alt delete to the kali vm and restart.

While it is restarting spam the space key. A the menu below will appear.

<img width="659" alt="chrome_QO2hhhgokF" src="https://user-images.githubusercontent.com/36571775/155652936-827ab7c7-3c60-4c38-9eb0-d40050e9b619.png">

Highlight the top option and press `E`

This will open another menu shown below

<img width="1197" alt="chrome_CS6PFCbNpg" src="https://user-images.githubusercontent.com/36571775/155652957-3301fd9b-b243-4fec-ae2e-e77c2710c55b.png">

We add the following line where it says linux after it says splash 

`single init=/bin/bash`

Next, hit control X to save and let the system load back up. You will now be in a root prompt.

## Mounting the root directory

`mount -rw -o remount /` this will mount the root directory

we can now change the password. 

`passwd`

When you are finished use the following commands

`sync`
`umount /`

All that's left is to power cycle. and you are finished!

