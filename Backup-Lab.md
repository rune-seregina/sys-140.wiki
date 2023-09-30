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
![image](https://github.com/rune-seregina/sys-140/assets/143445394/685cf019-a261-4072-b17d-e9ab7b9e2150)
#### e)
##### i)    Snip the “Saving State” with a progress bar.
![image](https://github.com/rune-seregina/sys-140/assets/143445394/c4c4176e-e56d-4e83-b857-851a5682bd1d)
##### ii)    QUESTION: What does this really mean? Why should you truly wait until it is complete?
The computer is making a copy of the VM- including all disks, files, apps, etc. Waiting until this "backup" is complete ensures that nothing is lost when trying to revert to that save state.
#### h)    Snip the overview data after your back up is complete.
![image](https://github.com/rune-seregina/sys-140/assets/143445394/abc3b888-f130-4911-a639-dea396c1f41b)
(note: I could not find the snapshot I took of the overview data, but I took this snapshot stating the last backup time of the files.)
#### k)    Snip the backed up file under File History’s restore window.
![image](https://github.com/rune-seregina/sys-140/assets/143445394/16a600ab-447f-4e05-a63d-7ff0b96e02d6)
#### l)    Validate the backed up file actually was restored. 
![image](https://github.com/rune-seregina/sys-140/assets/143445394/bd98dc14-b9d4-4655-8b95-0d6c8517deb5)

### 13)    Now, from the beginning …
#### b)    Snip the Snapshot Manager & your snapshots.
![image](https://github.com/rune-seregina/sys-140/assets/143445394/a9c7c38c-8e0a-470e-8757-96c46ff09db6)
#### c)    Select your mid save point snapshot, and then Go To and Restore it.
#### e)    QUESTION: Was your file there? Explain why, or why not. 
My picture was not there. This is because this snapshot was taken before the image file was put onto the drive. Since the VM just loaded all the files it had during the pre-picture save state, the picture was not there.
#### f)    Now let’s select your StartPoint Snapshot, and restore it.
#### g)    QUESTION: What just happened? Are your new hard drives you created there? Explain why, or why not.
The drives were created after the snapshot was taken, so when the snapshot was restored, the drives were no longer there, along with any files inside of them. The snapshot saved the drives of the system as they were, and the new drives did not exist in that version.

# Lab Journal
**Summary:** In this lab, I created new drives and partitions within my Windows 10 VM to explore different types of RAID and backing up files. Specifically, I created a striped partition and mirrored partition to contrast the availability of the files within them one one disk drive was unavailable. Then, I used a hack to make Windows file history available, and tested it by deleting an image file and then restoring the to it's original location. Throughout the lab, I took snapshot of my VM in different states and observed what happened when these states were restored (what was there? what wasn't?). 

**Reflection:** I found this lab more difficult than ones in the past. Some instructions were unclear (such as the final "backup" instructions, 12 e-g), but with clarity from the professor I was able to complete the lab clearly and in a timely fashion. I found the lab engaging and informative, and would like to see more labs like this in the future. 

**Questions:**
1) What is the largest capacity single hard drive you can find for sale on the internet(newegg.com or amazon.com are good options)? What is the capacity? How much does it cost? <br></br>
The largest capacity single hard drive I could find on sale on Amazon was a 20 TB external hard drive for $350.

2) What is the largest capacity single SSD you can find for sale on the internet(newegg.com or amazon.com are good options)? What is the capacity? How much does it cost? <br></br>
The largest capacity single SSD I could find on sale on Amazon was an 18 TB SATA drive for $170.

3) Find and compare 2 hard drives of the same capacity from the website newegg.com that have a significant price difference.  What may be the reason for this, include one specification to back up your thoughts. <br></br>
The WD Purple Pro 10 TB hard drive is $250. However the WD Red Plus 10 TB hard drive is $190. The red line is designed for home offices, while the purple line is designed for video systems and analytic servers so the WD purple drive is designed to withstand high qualities of continuous writing, and this specialized design could explain the price difference. Furthermore, the general difference between WD pro and plus drives is that pro drives have impact protection and a 7200 RPM rotation speed, where the plus drives do not have impact protection and have a 5400 RPM rotation speed. 

4) Compare an SSD to a Hard Drive. Do a feature-to-feature comparison for at least 2 features other than size. <br></br>
The SAMSUNG SSD T7 and the Seagate 2 TB external hard drive have similar prices, but different features. The SSD has a 1 TB capacity, a 1,050 MB/s speed, and weighs 58g. The HDD has a 5 TB capacity, a 120 MB/s speed, and weighs 190.5g.

5) Briefly describe the difference between SAN and NAS. Storage Area Network vs. Network-attached storage. <br></br>
NAS is a single storage device that stores data over (Wi-Fi or) ethernet. SAN involves a network of multiple devices that uses Fibre Channel connectivity. SANs are meant to connect data stored in blocks from devices to servers (associated with structured data). NAS is a centralized file server that allows multiple users to share data (associated with unstructured data).

