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
#### j)    QUESTION: What happened to your new folder? Explain why. 
![image](https://github.com/rune-seregina/sys-140/assets/143445394/bdf67381-d406-454a-86e5-a925149e37e6) <br></br>
Once the disk was put back online, the file was able to be accessed again! The directory to the file was recognized by the computer once the disk was back online so the files within the disk were able to be opened.

### 9)
![image](https://github.com/rune-seregina/sys-140/assets/143445394/d0db931f-d6a1-4f33-b57b-cfc17ee3687c) 
#### b)    QUESTION: What is the Total volume size? 
The total volume size of the disk is 1.16 GB.
#### c)    QUESTION: What is the Max available space? 
The max available space on the drive is 1.16 GB which matches the volume size of the partition.
#### d)    QUESTION: Explain why is this the case?
The size of the partition matches the total space on the drive because it is the only partition on the drive, taking up the entire space. There also happens to be no data on the drive taking up space in the partition, so it's full capacity is still available to be utilized. 
#### e)    Snip Disk Management, including all disks
![image](https://github.com/rune-seregina/sys-140/assets/143445394/e61a8644-6260-4969-a72d-f3005847bb40)

### 10)
#### a)    In File Explorer, go to your new drive and create a new file called “Mirrored File”
#### b)    Snip the new file in the new drive.
![unnamed](https://github.com/rune-seregina/sys-140/assets/143445394/3b1eb18d-c5ce-444e-9031-075c5a55f9b9)

### 11)
#### a)    Remove mirror from disk 2
#### c)    QUESTION: What happened to your new file? Explain why. 
The file was still in the drive even after the mirror was removed. This is because mirroring drives make two copies of files within the drive, so that even if the data is lost on one of the drives it is still there on the other drive. 
#### d)    Snip Disk Management, including all disks.
![image](https://github.com/rune-seregina/sys-140/assets/143445394/26d5612d-770f-4568-825b-c869e6be70b3)
 
### 12)    Backing up
#### i)    Snip the “Saving State” with a progress bar.
#### ii)    QUESTION: What does this really mean? Why should you truly wait until it is complete?
![image](https://github.com/rune-seregina/sys-140/assets/143445394/c4c4176e-e56d-4e83-b857-851a5682bd1d)


