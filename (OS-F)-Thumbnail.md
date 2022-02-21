### Tools and Commands

[Thumb Cache Viewer](https://github.com/thumbcacheviewer/thumbcacheviewer/releases/download/v1.0.3.7/thumbcache_viewer_64.zip)

1. Export thumbcache files with autopsy. 2. Open with Thumbcache View (GUI based) 3. You can use the hash in windows.edb to search for the rest of the meta data.

[Vinetto (xp)](https://sourceforge.net/projects/vinetto/files/latest/download)

Windows.edb

`C:\ProgramData\Microsoft\Search\Data\Applications\Windows\Windows.edb`

This file is not technically closed use the following command to close and repair it.

`esentutl.exe /p <file>` "esentutl.exe /p Windows.edb"

***

## What is a Thumbnail cache

- Feature implemented in Windows to cache thumbnail images of files for Windows Explorer view.
- These images are stored in a centralized Thumbnail Cache file.
- The Thumbnails are created for different types of files, including PNG, JPEG, BMP, GIF, DOCX, PDF, TIFF, AVI, PPTX,  HTML, and MP4.

***

### Types of caches that can be  created

Windows allows for different sized thumbnail images to be stored for each file. In Windows 7, there are a maximum of 4 sizes, 32x32, 96x96, 256x256 and 1024x1024 pixels. 

In Windows 10, the smallest size is 16 pixels and the largest 2560 pixels.

For each size a cache file exists, e.g., a cache file for thumbnail images of size 256x256 is stored as `thumbcache_256.db`

***

### Thumb records

Each thumbnail and its header are stored as a sub-record in the cache file. 

The sub-records stored in these files can be navigated using the thumbcache_idx.db file stored in the same directory. 

The index file has records of each, containing pointers to the locations of the associated sub-records.

Path `C:\ Users\IEUser\Appdata\Local\Microsoft\Windows\Explorer\thumbcache_* `

***

## Windows XP

Has hidden files containing thumbnails that are created automatically in any folder when an image or multimedia file is present.

Once they are generated they are never deleted. The thumbnails are never cleared/cleaned.

XP has its thumbnail dbs in a `thumbds.db` database

***

## Windows 7

in windows 7 the thumb cache is not really releveant as it does get deleted. the thumbs.db database is not created in folders except in network folders.

thumbcache files
- original file name or path is not available
- only a computed hash is available
   - can be matched up with hash available in windows search database to find corresponding files.

***

## Windows 8

They returned to the XP behavior. Thumbs.db is dropped into folde whenever it is browsed/opened

The files are never cleared!

### File Format of Thumbs.db

![chrome_k7vH2JbOFa](https://user-images.githubusercontent.com/36571775/155008499-ce12a356-b466-4e19-a0f1-4fb7bf1ed584.png)

***

## Forensic Value

Proves that a specific file was stored on a Windows systems 
Even if the file was deleted, its thumbnail remains in the cached file

Analysis of the ThumbCache file yields information such as the metadata of the original file, its cache ID, header checksum, data offset, data type, and data size. 

The metadata can give investigators critical information like when the file was created, its location on the file system, when it was last accessed, when it was last modified and much more
