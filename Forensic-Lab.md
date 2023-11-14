### Deliverable-1: Take screenshot of the portion that shows “File System Type” and “Volume Serial Number”.
![unnamed](https://github.com/rune-seregina/sys-140/assets/143445394/5856a065-ff8a-4ec1-8bbc-17e1d666bcc1)

### Deliverable-2: Answer the questions:
![unnamed](https://github.com/rune-seregina/sys-140/assets/143445394/10bcf36f-9993-45e8-b6fa-b1ff36b9aee8)
#### a) How many files do you see with the extension “.JPG”
There are two files with the extension .JPG
#### b) What is the name of the file with the extension “.mp3”
The name of the file with the extension .mp3 is "Scientific control.mp3"

### Deliverable-3: Screenshot of displaying only deleted files with fls on 1bitoff.dd image
![unnamed](https://github.com/rune-seregina/sys-140/assets/143445394/285ef852-fd6d-40b1-bd58-5e85ebbb2eb4)
* note that the -d flag would also display all of the deleted files using the command fls

### Deliverable-4: Screenshot of displaying only directories with fls on 1bitoff.dd image
![unnamed](https://github.com/rune-seregina/sys-140/assets/143445394/0477bc85-33d8-4604-b80b-63f56fd3359f)

### Deliverable-5: Screenshot of displaying Export_me.JPG on your Kali VM. (Double click on the exported file)
![unnamed](https://github.com/rune-seregina/sys-140/assets/143445394/2ec9568e-1a01-4779-89ee-20cc2bc03bd1) <br></br>
![unnamed](https://github.com/rune-seregina/sys-140/assets/143445394/8dc9b554-7b59-4a64-a38c-64ab5e541dc3)

### Deliverable-6: Screenshot displaying the md5sum value of the other .JPG file.
![unnamed](https://github.com/rune-seregina/sys-140/assets/143445394/fa213c9a-df70-4f22-99e0-be2fdb940cfd) <br></br>
![unnamed](https://github.com/rune-seregina/sys-140/assets/143445394/65558d45-23fd-476b-8deb-a6082fb9d1e5)

### Deliverable-7: Screenshot of playing the file with MPG file.
![unnamed](https://github.com/rune-seregina/sys-140/assets/143445394/194ffa43-30ec-4d92-bcd8-336573e33f49)

### Deliverable-8: Screenshot of the portion of the results from the fcat that displays the real type of the Scientific control.mp3 file.
![fcat1](https://github.com/rune-seregina/sys-140/assets/143445394/66770e51-79e9-41d3-b8c1-4bbb4955af61) <br></br>
![fcat2](https://github.com/rune-seregina/sys-140/assets/143445394/b7073b1c-4864-44a2-912d-27bedc2e167a)

### Deliverable-9: Answer the question: How many image files in this disk *might* still be obtained (recovered) by a forensic tool?
![unnamed](https://github.com/rune-seregina/sys-140/assets/143445394/b819d6cc-abda-44eb-be4b-2d83dae14417) <br></br>
There are four image files in the disk that might still be obtained by a forensic tool.

# Lab Journal
**Summary:** In this lab I used a few different tools for forensic analysis, namely fsstat, fls, and fcat which are tools from The Sleuth Kit & Autopsy. Fsstat displays general information about a file system. Fls lists the files and directories within a file system, including deleted files. Fcat can output the contents of a file based on the type of file. These three tools play a part within the bigger concept of forensic investigations. The tools used in this lab can be thought to fit into the "searching" phase of a forensic investigation because we were searching for specific file types and contents. Forensics is an important idea in cybersecurity because being able to understand the "fingerprints" left in a system when something goes wrong is critical in protecting systems.

**Reflection:** I found this lab very useful and interesting in describing the tools used in digital forensics. Working with a few different types of tools and files gave me a good grasp on how important imaging can be. I found the lecture very informative as well and this lab went along great with the concepts covered in the lecture. The instructions were easy to follow and provided a few instances to teach myself which was helpful. I think these tools would be useful or at least fun to experiment with in the future!

# Forensic Images
**What is a digital forensic image?** <br></br>
A digital forensic image is an exact copy of a device's storage (usually a disk or hard drive). The process of creating an image of a device's storage involves duplicating the entire contents of the original device, included allocated space, unallocated space, and deleted files. An image allows digital forensics investigators to examine and recover data from a device without damaging the integrity of the data that they are collected, as to be used in court. Digital forensics images provide evidence about events on a device, with a timeline and timestamps, and other evidence related to a cybercrime or data breach.

**What is "proprietary forensic image format" and what is "raw forensic image format"?** <br></br>
A proprietary forensic image format is a term that refers to a specific file format as created by a specific forensic tool. "Proprietary" is used to describe something that is owned by a third-party, in this case the owners of a forensic tool or software. Without the tool, the image file cannot be read, since it is specialized specifically for the tool. A raw forensic image format is an unaltered version of an image file, and can be read by any forensics tool. A proprietary format may have tool-specific advantages, and a raw format is a more transparent and universal way of analyzing image files. 

**What is a write-blocker and how is it used during imaging a hard disk?** <br></br>
A write-blocker, as it's name suggests, blocks write functions on the original device, ensuring the integrity of the data on that device. A write-blocker will stop any updates to the operating system that change the state of the system exactly as it was at the time that it is being investigated. It also blocks researchers from being able to make any alterations, but still granting them permissions to access and read through the directories and files. On a hard disk, it could be a physical tool that sits between the disk and the researcher to ensure that any activities done on the hard disk's files do make any changes to the original files. 
