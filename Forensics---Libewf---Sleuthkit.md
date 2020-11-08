#  Libewf + Sleuthkit

## Installing programs

sudo apt install ewf-tools

sudo apt install sleuthkit

## EWF commands
The ewf-tools suite (libewf) is used on Linux to work with EWF files.
[Input Picture here]

### EWF Verify
Use ewfverify to verify data stored in the EWF format (Expert Witness
Compression Format).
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
