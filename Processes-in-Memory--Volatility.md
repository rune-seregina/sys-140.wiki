#### 1. What was the image date and time? <br></br>
![image](https://github.com/rune-seregina/sys-140/assets/143445394/6890ddd0-8a57-488b-9d88-f6ea10ff92a7)
The image date was 2005-07-04 and the time was 18:30:32.

#### 2. How many Handles are open for Firefox? <br></br>
![firefox](https://github.com/rune-seregina/sys-140/assets/143445394/830e3384-b5aa-4f9c-9d20-ff423010f905)
189 handles are open for Firefox.

#### 3. What is the Process ID for Firefox? <br></br>
![unnamed](https://github.com/rune-seregina/sys-140/assets/143445394/9e902fc6-874f-4261-ac8d-5317cbfdd813)
The Process ID for Firefox 3276.

#### 4. Take a screenshot of the full path to the Firefox program, and annotate it to highlight this path. <br></br>
![firefox2](https://github.com/rune-seregina/sys-140/assets/143445394/da8198dd-ae64-4230-a638-b3e372cb7fb3)

#### 5. Take a screenshot of the hashes, and annotate it to highlight the hash for the user Sarah:<br></br>
![image (1)](https://github.com/rune-seregina/sys-140/assets/143445394/cb0165f5-eb67-4bae-a940-8e57138b45e0)

#### 6. Take a screenshot of the directory contents, and annotate it to highlight the file that was extracted.  It should be the same size as the file in the above screenshot that starts with executable.XXXX.exe.  The XXXX will be the process ID: <br></br>
![image (2)](https://github.com/rune-seregina/sys-140/assets/143445394/0ad8d800-b0cd-414d-b5f0-415b560a753b)

Examine Another RAM capture: <br></br>
#### 7. Snip of pslist output <br></br>
![image](https://github.com/rune-seregina/sys-140/assets/143445394/30d47fb8-310d-407a-b7fa-0de373a2355a)
#### 8. Snip of imageinfo output<br></br>
![image](https://github.com/rune-seregina/sys-140/assets/143445394/dff74c91-219e-40f1-932e-784075520c86)

***

# Lab Journal
**Summary:** In this lab, I used volatility is a tool used to extract and examine the contents of memory stored as memory image files. Using multiple sample image files, I was able to gather data within these image files such as image date and time, process lists and information about those processes (such as Firefox), and password hashes. I also learned about the importance of acknowledging the entire path of a process to find where malicious files may be running. I practiced using command line and even learned a shortcut to running command line within a directory. 

**Reflection:** I think I learned the most from this lab compared to other labs. The idea of exploring a memory image file is very applicable to cybersecurity and digital forensics directly. I had fun running the prompts and I hope to get better at using command prompt in the future. The lab instructions and questions were easy to understand and to follow. I had to try multiple times during the last two questions for the assignment as copying the volatility program into the memory image folder did not work, but putting the image file into the file with the volatility program did work.