### Tools and Commands


## What is a Thumbnail cache

- Feature implemented in Windows to cache thumbnail images of files for Windows Explorer view.
- These images are stored in a centralized Thumbnail Cache file.
- The Thumbnails are created for different types of files, including PNG, JPEG, BMP, GIF, DOCX, PDF, TIFF, AVI, PPTX,  HTML, and MP4.

### Types of caches that can be  created

Windows allows for different sized thumbnail images to be stored for each file. In Windows 7, there are a maximum of 4 sizes, 32x32, 96x96, 256x256 and 1024x1024 pixels. 

In Windows 10, the smallest size is 16 pixels and the largest 2560 pixels.

For each size a cache file exists, e.g., a cache file for thumbnail images of size 256x256 is stored as `thumbcache_256.db`

### Thumb records

Each thumbnail and its header are stored as a sub-record in the cache file. 

The sub-records stored in these files can be navigated using the thumbcache_idx.db file stored in the same directory. 

The index file has records of each, containing pointers to the locations of the associated sub-records.

Path `C:\ Users\IEUser\Appdata\Local\Microsoft\Windows\Explorer\thumbcache_* `

