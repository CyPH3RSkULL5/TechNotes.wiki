#  Libewf + Sleuthkit

The setup for this requires the VHD from windows to use the MBR partition table format

## Installing programs

sudo apt install ewf-tools

sudo apt install sleuthkit

## EWF commands
The ewf-tools suite (libewf) is used on Linux to work with EWF files.
[Input Picture here]

### EWF Verify
Use ewfverify to verify data stored in the EWF format (Expert Witness
Compression Format).
`ewfverify [E01 File]`
[input picture here]

### EWF Info
Use ewfinfo to determine information about the EWF format (Expert Witness
Compression Format).
[input pic]

### EWF Acquire
Use ewfacquire to acquire data from a file or device and store it in the EWF
format (Expert Witness Compression Format).

### EWF Mount
Use ewfmount to mount an Expert Witness Compression Format (EWF) image file

`sudo ewfmount [E01 file] mountpointFolder`

**you wont have access to the mountPointFolder**

You can do `sudo ls -al [mountPointFolder]` to view the contents

There should be a file called **ewf1**. This file is the raw dd image of the disk stored within the E01 file. This file can be mounted and accessed. 

## Instructions
1. Verify the EO1 file
2. Mount the E01 File
3. Check the mount succeed with ls. You should see a ewf1 file
4. Do a fdisk -l on the E01 to see the paritions and calculate the offset for step 5
5. mount the ewf1 file to a mountpoint to access the files
6. 

# Mounting multiple partitions from one image
Mounting full Drive instead of partition
sudo losetup -f -P -r $DD_Image
losetup -l  # Find the loopback with the drive.
sudo mount -r /dev/$LoopBack $MountPoint Mounts the partition in ro. $LoopBack should be the loopback + p then partition number
sudo mount -r /dev/loop0p1 /tmp/test/