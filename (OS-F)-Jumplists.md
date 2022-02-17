## Tools and Commands

[JumpListExplorer](https://f001.backblazeb2.com/file/EricZimmermanTools/JumpListExplorer.zip)

### Commands



### Intro to Jumplists

Similar to other Most recently used or frequently used artifacts.

- Not based on a .lnk files or registry store. A jump list can contain lnk files but not all of them.

- some distinctive features are that they contain lists of MRU or MFU items organized by application

- these lists retain several hundred items

- the items may remain on the list even when they are deleted from the volume

- Deleted items from the list can be detected. 

- Jump lists are the thing at the bottom when you drag up

***

### Jump List Item Types

![chrome_QzCO113yD9](https://user-images.githubusercontent.com/36571775/154544641-001c13cf-1eb4-47e3-8f2b-723e300bb70e.png)

***

## Jump List database Locations

`C:\Users\[Profile]\AppData\Roaming\Microsoft\Windows\Recent\`

Under these two directories

- `AutomaticDestinations\[AppID].automaticDestinations-ms`

- `CustomDestinations\[AppID].customDestinations-ms`

***

### Jump Lisit AppID

AppID is based on the process name or can be specified by the application
- Different command arguments for the same application may result in different AppIDs

*Applications can have more than one AppID

***

AppIDs are same across systems
- AppID can be used to identify the application owning a destination file

Permits the investigator to selectively investigate destination files

***

### Common AppIDs

![chrome_5vUFtgPyMO](https://user-images.githubusercontent.com/36571775/154545449-c8007677-4f09-4f6c-aead-1b158ef85720.png)

