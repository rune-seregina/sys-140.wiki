## Pt 1: Device Manager
### What uses the I/O port address 60 ? (remember, zeros on the left have no value) Show with snip:
![image (4)](https://github.com/rune-seregina/sys-140/assets/143445394/531f44c2-3c81-4970-87e7-b17adbe188b3)
### Find the port address range of a 3D video card. Snip below labeled with what device it is:
![unnamed](https://github.com/rune-seregina/sys-140/assets/143445394/2d9d663c-6c55-4a90-8c00-f1390a5ef4f6) <br></br>
"VM SVGA 3D" driver for Linux or Windows virtual machines
### Interrupt Requests are still used. Scroll down to the interrupt requests (IRQ) and find the interrupt for the PS/2 keyboard, snip below.:
![image](https://github.com/rune-seregina/sys-140/assets/143445394/699dbb2d-3bb6-4aa2-8f6e-325889e55a45)
## Pt 2: PerfMon
#### This graph is showing both percent processor time and average disk bytes/read.
### Screen Snip of your graph:
![image](https://github.com/rune-seregina/sys-140/assets/143445394/db9c6a91-fe29-40ef-aa4a-1f019027c84e)
#### Create a monitor with two counters and explain what the relationship between those counters reveals. So, in our example above, we saw that processor time and disk average read were related. Find another relationship by using this tool.
### Which two counters did you choose to use and why?
I chose IO Write Operations/sec and IO Read Operations/sec. I wanted to see if there was any noticeable difference between the time it takes for the system to write versus read IO operations, or if they were possibly inverses of each other. I knew there was going to be some relation since they were both related to input and output but I wanted to find out what the relationship was. 
### Snip of graph in action:
![image](https://github.com/rune-seregina/sys-140/assets/143445394/501483e4-c1ae-40eb-9475-375a4663630c)
#### Make 2 general statements about this report.
The total CPU % that the process used was 1, and the utilization was 5%, classifying it as a low CPU load. <br></br>
The I/O per second rate was 8 during the 60 second time-frame that the data was collected. 
***
# Lab Journal 
**Summary:** In this lab, I succeeded in exploring I/O port addresses and observing how a system uses ranges of circuits to manage I/O. I did this by finding the port addresses and interrupt requests of multiple parts of the machine. Then, I learned how to generate a system performance report using performance manager. I did this by making two graphs of related processes and observing how those processes can be displayed and compared to each other to understand a system's performance. Finally, I learned how to generate and save data collected over time within performance manager to more effectively collect data and analyze reports. 
 
**Reflection:** This lab was mostly easy to follow and to understand, but I think I have a little trouble understanding the I/O ports and what IRQ is. I like that this lab was pretty hands-on in allowing me to generate my own graph and analyze it but it was not my favorite lab in terms of keeping me engaged. 