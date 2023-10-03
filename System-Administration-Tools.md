### 1) Psinfo: Run psinfo by typing psinfo in the directory with the program:
#### a) Screenshot the output from your VM’s psinfo
![image](https://github.com/rune-seregina/sys-140/assets/143445394/9c790150-1052-44a3-8902-ad6ee84d7fea)

### 2) du “c:\Program Files\*”
#### a) Take a screenshot of the output from the above command
![image](https://github.com/rune-seregina/sys-140/assets/143445394/78505e83-f49c-4406-9d44-0427b89ab449)

### 3) Using the help information from du, that is du /? ,  look at the switches and choose one to add to the beginning of this command to make du show size in KB of all subdirectories.
#### a) Take a screenshot of the output of du running with that switch.
![unnamed](https://github.com/rune-seregina/sys-140/assets/143445394/e3ac47ce-2451-4883-8439-3e2538e4be70)

### 4) Convert hex to decimal and decimal to hex from the command line:
#### a) Show the output of this command converting eee2 to decimal with a screenshot
#### b) Show the output of this command converting decimal to hexadecimal
![image](https://github.com/rune-seregina/sys-140/assets/143445394/1f6c33d4-d237-4de5-ad7f-0faa34ed0c59)

### 5) Tool 1:
#### What is the tool? 
Junction

#### Screenshot of output:
![image](https://github.com/rune-seregina/sys-140/assets/143445394/fe318c75-e0e2-44f0-bdfe-e9488cfec699)

#### Demonstration of specific function:
![image](https://github.com/rune-seregina/sys-140/assets/143445394/34dc22d6-0416-4890-9c32-2cf0d1903efd)

#### How might this tool be useful?
Junctions are a way to point one directory to another directory. They are used for path redirection, such as pointing to nonexistent paths on a drives.

### 5) Tool 1:
#### What is the tool? 
VMMap

#### Screenshot of output:
![image](https://github.com/rune-seregina/sys-140/assets/143445394/737da08a-3c47-4ea1-8ea6-ee5fdf7c4ec2)
![image](https://github.com/rune-seregina/sys-140/assets/143445394/d841ce17-b773-4416-8b9a-132c14cb2b7b)


#### Demonstration of specific function:
![image (3)](https://github.com/rune-seregina/sys-140/assets/143445394/84f90c29-aa85-4e2c-b988-499da8abe3b8)

#### How might this tool be useful?
VMMap is used to analyzes processes within virtual memory and to resolve virtual memory usage issues, such as determining the cause of virtual memory fragmentation. It provides specifics and details about where allocated memory is utilized.

# Lab Journal
**Summary:** In this lab, I explored some of the tools within Window's System Internals. I learned that many commands have "switches" that run specific commands or change how the command is run. I tried running the commands psinfo and plist to see the type data they displayed. I also ran the disk usage command. Then, I was tasked with researching how to run a command that would convert hexadecimal to decimal. My last task involved researching two other tools within the program and demonstrate how they run and how they might be useful.

**Reflection:** I liked that this lab had multiple things for me to figure out on my own because I feel like I learn and retain information better if there is a difficulty or learning curve associated with it that I must overcome. All the tasks given were easy to figure out but felt rewarding to solve, same with the independent research. System internals feels like it may be a useful to to understand in the future, so I appreciated the introduction to it's features. 

**Tools Used:** <br></br>
psinfo: gathers information about the local system (uptime, kernel version, etc)  <br></br>
pslist: displays statistics and details about processes that start with "exp"  <br></br>
disk usage: displays disk space usage for directories and subdirectories <br></br>
hex2dec: calculates from hexadecimal to decimal or viceversa<br></br>
junction: sets one directory as an alias to another directory<br></br>
vmmap: displays graphical representations of virtual and physical memory analysis utility


