#### 1. How many physical disks are there and what are their capacities (do not include CD-ROM)?
![unnamed](https://github.com/rune-seregina/sys-140/assets/143445394/b1629e9d-cc4b-46e5-a47c-86e64ead75db) <br></br>
There is one physical disk called Disk 0. It has 60.0GB of space and is a basic disk.

#### 2. How many partitions are on these disks and what are their capacities?
There are two partitions, one called "System Reserved" with 549 MB of space, and one called C: with 59.46 GB of space. They are both primary partitions. 

#### 3. List the two “drive letters” used and their details:
There is only one drive letter, it is directory C:. It is a local disk, a boot disk, and a primary partition. It has 59.46 GB NTFS.

#### 4. What file system is being used by these drives? You can right-click on a volume to get more details if you need to.
Both System Reserved and C: use the file system NTFS.

### Type: list disk
#### 5. Snip output:
![image](https://github.com/rune-seregina/sys-140/assets/143445394/d9262449-5bad-4cb5-8492-df6e5b8d617a)

### Type: list volume
#### 6. Snip output:
![image](https://github.com/rune-seregina/sys-140/assets/143445394/61499159-5e77-44c5-8738-8d59dff39a80)

#### 7. Which volume number is the C drive assigned to? (show with snip)
![diskc](https://github.com/rune-seregina/sys-140/assets/143445394/24674374-6043-4b45-8377-ca97ef0d3a42) <br></br>
the C drive is assigned to Volume 2. 

#### 8. Is Disk 0 a boot disk? (show with snip)
![disk0](https://github.com/rune-seregina/sys-140/assets/143445394/d68872f6-521c-4984-a6cb-57a123f37e8b) <br></br>
Yes, Disk 0 is a boot disk. 

#### 9. What is Allocation Unit Size (block size) on for this file system? What Allocation Unit Sizes are supported?
![unnamed](https://github.com/rune-seregina/sys-140/assets/143445394/a7279038-9a81-4335-b1df-3e2ae6974392)<br></br>
The Allocation Unit Size for this file system is 4096.  The supported Allocation Unit Sizes are 512, 1024, 2048, 4096, 8192, 16K, 32K, 128K, 256K, 512K, 1024K, and 2048K for NFTS file systems.

#### 10. What are the three stages run by chkdsk?
![unnamed](https://github.com/rune-seregina/sys-140/assets/143445394/7024d5f9-16f0-489b-8de0-39b155b0ea02) <br></br>
Stage 1 is examining basic file system structure. Stage 2 is examining file name linkage. Stage 3 is examining security descriptors. 

# Lab Journal
**Summary:** In this lab, explored the drives on my Windows 10 VM, including the partitions on the drives. Then, I used command line to learn more about the details of these drives by running commands that lists the disks, list the volumes, and give drive details when selected a particular disk to inspect. I also learned how to check if my disk is running smoothly by running "chkdsk". I particularly looked at allocation unit sizes and if a selected disk was a boot disk.

**Reflection:** This lab was helpful in providing insight that the lecture covered. Being able to actually see drive partitions and their sizes and uses was helpful to my understanding. I think this is information can be helpful to me in the future if I ever have problems with my drives. All the lab instructions and questions were clear and I did not struggle with any part. 

**Definitions:** <br></br>
file system: in charge of storing and organizing data, files, and directories and determines how data is stored on a drive <br></br>
physical disk: hardware or a hard disk inside (or attached to) a computer, the primary storage component for a device <br></br>
volume: aka logical drives, an area of a partition that is assigned a letter that provides structure and organization <br></br>
partition: an area of a hard disk that is treated as a separate unit and can be further divided, allows the drive to accept data from operating systems <br></br> 