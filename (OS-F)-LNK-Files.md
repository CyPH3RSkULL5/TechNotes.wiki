### Tools and Commands

[LECmd Direct Download](https://f001.backblazeb2.com/file/EricZimmermanTools/LECmd.zip)

[LNKanalyzer (Mark Woan)]()


## LNK Files Overview

A file shortcut in Microsoft Windows is a small file containing a target URI (Uniform Resource Identifier) or GUID (Globally Unique Identifier) to an object, or the name of the target program file that the shortcut represents.

The file has a extension as .lnk and hence it is also called as a link file. These files are used everywhere in windows. On your desktop, you see many such link (shortcut) files. In order to create a shortcut just right click on that particular file or folder and select the option ‘Create Shortcut’.

### Forensic Uses

Many a times when a crime is committed the actual files related to the crime are deleted from the system. This makes the task of attributing evidence difficult, ie, how do we prove that a file existed on a system when it is no longer visible. Analyzing the link files or the shortcut files is one way of doing this. Now you might ask how link files can be useful in this case? You can extract a lot of vital information about a particular file just by analyzing its link/shortcut file. Not only do you get the various timestamps of the file (created, modified and accessed times), but you also get the full path (location) of the target of that shortcut and also the volume serial number of the partition on which the file was located. This can be used to prove that not only did a file exist at the given target location, but it was present on a specific partition matched by the volume serial number. Also you get the actual MAC address of the system on which the file was located.

***

### LNK Locations

| XP | Location |
|:---| :------- |
| Recent | C:\Documents and Settings\<Username>\Recent |
| Start Menu | C:\Documents and Settings\<Username>\Start Menu |
| Office Documents | C:\Documents and Settings\<Username>\Application Data\Microsoft\Office\Recent |

| Vista, 7, 8, and 10 | Location |
| :------------------ | :-------- |
| Recent | C:\Users\<Username>\AppData\Roaming\Microsoft\Windows\Recent |
| Start Menu | C:\ProgramData\Microsoft\Windows\Start Menu |
| Office Documents | C:\Users\<Username>\AppData\Roaming\Microsoft\Office\Recent |

***

### Investigating File Shortcuts

**File Signature** `4C 00 00 00`

LNK files provides information about
- Target file
   - Location (Full path where file is located)
   - File name
   - Size of target file
   - Target Timestamps (Created, Accessed, Modified)
   - File attributes (Read Only, System, Hidden, ..)
- About Media
   - Storage Media type (Fixed disk, CD, Removable media)
   - Volume serial number
   - Machine MAC address
   - Birth & current volumeid
   - Machine’s Computer (NETBIOS) name

