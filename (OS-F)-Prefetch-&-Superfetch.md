## Tools + Commands

[Zimmerman Tools](https://ericzimmerman.github.io/#!index.md)

Quick Tool Download: [PECmd](https://f001.backblazeb2.com/file/EricZimmermanTools/PECmd.zip) | [WinPrefetchView](http://www.nirsoft.net/utils/winprefetchview-x64.zip)

[Timeline Viewer add on for CSVs](https://f001.backblazeb2.com/file/EricZimmermanTools/net6/TimelineExplorer.zip)

[WinPrefetchView Commands](https://www.nirsoft.net/utils/win_prefetch_view.html)

### Commands

**PECmd**

// Prefetch Location : C:\Windows\Prefetch

`-f ` File to Process (this or -d is required)
`-d ` Directory to Process
`--csv / json / html` Output file

***

## Basics

**Purpose:** Used by windows to optimize boot and program startup.

Location for all prefetch files `C:\Windows\Prefetch`

Files will have `.pf` extension with the structure of `<ProgramName>.<ProgramExtension>-<Hash>.pf`

**Programs executed from different locations create additional prefetch files **

***

## Prefetch Details

### File Signatures for different OS'

| OS | File Signature |
| :---        |    :----:   |
| XP | `11 00 00 00` followed by ascii `SCCA` |
| Vista/7 | `17 00 00 00` followed by ascii `SCCA` |
| 8/8.1 | `1A 00 00 00` followed by ascii `SCCA` |
| 10 | `MAM` (ascii) followed by `04` (hex)|

### Forensics Significance

Prefetch file contains:
- File path for files/folders accessed during first 10 sec of application run
- Number of times application was run
- Last time application was run
- Media information for volumes accessed
- Volume serial number **Could be an External drive or USB!**
- Volume creation date

**EVEN IF PROGRAM HAS BEEN DELETED PREFETCH FILES WILL REMAIN**

Creation Time: First time run
Modifiy time: Last time run

You cant differentiate which user has run the program since prefetch files are created at a system level.

### Disabling Prefetch

Navigate to: `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Memory Management\PrefetchParameters` and enable the setting `EnablePrefetcher`

- 0 = Disabled
- 1 = Application launch prefetching enabled
- 2 = Boot prefetching enabled
- 3 = Application launch and boot enabled

**3 by default, 0 for disabling**

## Prefetch Hex Format

![prefetch](https://user-images.githubusercontent.com/36571775/151851212-bb42d1b6-f500-44cd-91e7-047f6b67e729.PNG)


