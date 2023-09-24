#### Take a screenshot of a list of threads for 7zip: <br></br>
![image](https://github.com/rune-seregina/sys-140/assets/143445394/83ea076f-09ab-4ca5-a340-18ddee58fc86)

#### 1) What is the TID: <br></br>
The Thread ID for 7zip is 2520.

#### 2) What is the start address: <br></br>
The start address for 7zip is 7zFM.exe+0x96950.

#### 3) Take a Screen Snip of a Stack from a Thread: <br></br>
![image](https://github.com/rune-seregina/sys-140/assets/143445394/c6914977-e8b7-48c1-ad7f-894af06c7db8)

#### 4) What is the name of the Windows calculator program? <br></br>
![image](https://github.com/rune-seregina/sys-140/assets/143445394/5ce8900a-25a1-45b9-ab93-da907c5cec47)
win32calc.exe

#### 5) Where is it located? <br></br>
win32calc.exe is located under the parent process explorer.exe.

#### 6) What program did you research? <br></br>
I researched VLC Media Player. 

#### 7) What process do you believe launches when this program is running? <br></br>
When VLC Media Player is running, the program vlc.exe is launched. 

#### 8) Snip the process you believe is associated with this program: <br></br>
![image](https://github.com/rune-seregina/sys-140/assets/143445394/5e3e4b1c-e63d-48e7-948f-ce963b50655b)

***

# Lab Journal

**Summary:** The purpose of the Process Monitor lab was to learn and explore how Windows runs processes using a process monitor. Within the process monitor, I found threads and the memory allocated to those threads (stacks) associated with running processes such as 7zip, Windows calculator, and VLC Media Player. Processes can be explored to retrieve information about where a program is executed. I observed that the Windows calculator app's process ran under a parent process, namely explorer.exe. I also learned that VLC Media Player's process is named vlc.exe. This is the type of information I learned to gather from a Process Monitor.

**Reflection:** After the completion of the lab, I understood  how processes are created to run programs, how threads make up the executions within processes, and how stacks are blocks of memory created and reserved for threads. This lab was not my favorite as I feel like it did not go very in depth with the topic it covered. Still, the instructions and questions were clear and easy to follow. It was fun to explore the resources used by running programs, especially those in the background that you don't usually get to see.