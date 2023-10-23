### Deliverable-1: Screenshots from "ping champlain.edu" and "nslookup champlain.edu" 
![image](https://github.com/rune-seregina/sys-140/assets/143445394/dc0d385c-5f5d-47ec-a6c0-1ae5a99a89dd)
![image](https://github.com/rune-seregina/sys-140/assets/143445394/b0b6495e-8bda-4f03-8b09-a73e9c6677b8)

### Deliverable-2: Answer the question: How many stops along the way does the tracert for UVM vs. University of Kiev take?
![image](https://github.com/rune-seregina/sys-140/assets/143445394/e2abd6ca-c1a5-4366-b86f-a48b47f1416d) <br></br>
The tracert for UVM took 9 steps and the tracert for University of Kiev took 16 steps.

### Deliverable-3: Screenshot of the results from "getmac"
![image](https://github.com/rune-seregina/sys-140/assets/143445394/bcfed70f-2702-43e7-a8d3-461b523d5a12)

### Deliverable-4: Screenshot of the results from "hostname"
![image](https://github.com/rune-seregina/sys-140/assets/143445394/e511ff4b-82c4-465c-afa3-745112ac9a6d)

### Deliverable-5: Answer the questions
#### a) When you right-click the Windows button and go to the System, does the computer name match your output?
![image](https://github.com/rune-seregina/sys-140/assets/143445394/9edf2eb2-487a-4101-b263-58d8131126f0) <br></br>
Yes, the computer name when running hostname matches the hostname within the system.
#### b) What is the full computer name? This full computer name is also called the Fully Qualified Domain Name FQDN.
The full computer name matches the computer name when running "hostname".

### Deliverable-6: Screenshot of the results from "netstat"
![image](https://github.com/rune-seregina/sys-140/assets/143445394/e8994cef-6408-4ea3-a289-69cdd3f2d7f3)

### Deliverable-7: Screenshot of the results from "netstat -s -p tcp -f"
![image](https://github.com/rune-seregina/sys-140/assets/143445394/eefd8529-8c70-46b5-9ede-c1af02ee6aee)

### Deliverable-8: Screenshot of "netstat -e -t 5" running
![image](https://github.com/rune-seregina/sys-140/assets/143445394/2da78d53-18cc-4309-a421-4bc9226193c7)

### Deliverable-9: Screenshot of access to Ubuntu web page from your Windows VM.
![image](https://github.com/rune-seregina/sys-140/assets/143445394/f704f2be-5430-4623-8d20-fc2e5d45a512)

### Deliverable-10: Screenshot of the results from "netstat -b -P tcp"
![image](https://github.com/rune-seregina/sys-140/assets/143445394/bec9344c-e1d7-4067-b10f-ed38fe51258c)

### Deliverable-11: Answer the questions:
#### a) Can you identify the connection to your Ubuntu VM?
Yes, I can identify the connection to my Ubuntu VM from the IP address (192.168.141.128). 
#### b) What application has established the connection?
svchost.exe
#### c) What is the "State" for that connection?
TIME_WAIT

### Deliverable-12: Screenshot of the results from "ipconfig /all"
![image](https://github.com/rune-seregina/sys-140/assets/143445394/c61f9a59-9592-45cf-af4a-54f211182b2a)

### Deliverable-13: Answer the question: Your IPv4 Address is your VMs own IP address. Ping this IP address (the one you just found in the ipconfig /all) and examine the output. What about the output of this ping command tells you that you might be pinging yourself?
![image](https://github.com/rune-seregina/sys-140/assets/143445394/0b8832fc-e747-4c56-aede-19be52db4186) <br></br>
My receiving address is the same as the responding address, meaning I am pinging myself.

# Lab Journal
**Summary:** In this lab, I explored concepts related to networking and IP addresses in order to introduce myself to the tools related to networking within Windows. This involved using commands such as "ping", "nslookup", and "tracrt" to learn the basic ways that computers communicate using hostnames, IP addresses, and transporting data through different networks. Then, I ran the "hostname" and "netstat" commands to observe the information I can gather about my host machine and TCP connections to my host machine, even including flags to sort the netstat command to view valuable information. Finally, I established a connection between my Ubuntu VM and my Windows 10 VM to explore how two computers communicate even on the same IP address. 

**Reflection:** I found this lab helpful in understanding the tools within Windows for networking and TCP ports. It was interactive and easy understand. One problem I faces was when I was attempting to access the webpage of my Ubuntu VM's IP address within my Windows 10 VM, as the instruction did not specify to check that the two VMs were on the same network adaptor, so the webpage would not load until this was fixed. It would also be nice to have a reminder within the labs to open command prompt as administrator because I noticed that I will forget sometimes if it is not directly stated, but I will keep it in mind in the future. 