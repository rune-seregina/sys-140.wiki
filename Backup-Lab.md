### 1)
#### a)    Select (not Run!) your Windows 10 VM via VMware. 
#### b)    Then under VM > Snapshot > Take Snapshot > Name it: your_name_StartPoint  
![image](https://github.com/rune-seregina/sys-140/assets/143445394/ece4b21b-6e20-415a-84f8-068ba328cd3b) <br></br> <br></br>

### 2)    Next, let’s add 2 same size drives to your VM (1Gb)
#### c)    Snip VM Setting, including your 2 new disks.
![image](https://github.com/rune-seregina/sys-140/assets/143445394/266b18f2-cd65-40c5-b48a-cbde04453b26)

### 5)    Time for a RAID (combining multiple physical disk drive components into one)
#### a)    Disk Management’s Lower Pane > Click on one of the new disks > Action > Create New Striped Volume > Add both disks > Assign drive letter > Label it: FirstName_Stripe & Perform Quick format for this volume using NTFS > Next & OK out.
![unnamed](https://github.com/rune-seregina/sys-140/assets/143445394/c570ce4e-347d-4d82-85ef-c8368834cac1)

### 6)    Create a file in new storage
#### a)    In File Explorer, go to your new drive and create a new file called “Striped File”.
#### b)    Snip the new file in the new drive.
![image](https://github.com/rune-seregina/sys-140/assets/143445394/b859fe38-315a-474d-b841-4f4331b7c720)

### 7)
#### g) QUESTION: What happened to your new file? 
![image](https://github.com/rune-seregina/sys-140/assets/143445394/bcadfbfe-addb-49a7-af41-e570fede188b) <br></br>
The new file disappeared. The file was only stored on one disk and when the disk was set offline, the directory to the file no longer existed and the file was unreachable until the disk was put back online.
#### j)    QUESTION: What happened to your new folder? Explain why. _______________