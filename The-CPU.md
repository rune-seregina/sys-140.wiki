## 0. Lab Setup <br></br>
![image](https://github.com/rune-seregina/sys-140/assets/143445394/a2a322fd-2c3a-4d8b-b0a6-abea55f8c4ce)<br></br>
## 1. Create an instruction which moves number 5 to register R00.<br></br>
a. <br></br>
![unnamed](https://github.com/rune-seregina/sys-140/assets/143445394/f1d2294e-dda9-40c1-a2b6-5bb1784c55c7) <br></br>
## 2. Execute the above instruction. <br></br>
![unnamed](https://github.com/rune-seregina/sys-140/assets/143445394/b626cfa3-e5ea-4146-a36a-ee5b4b48b867) <br></br>
## 3. Create an instruction, which moves number 7 to register R01.  <br></br>
a.  <br></br>
![unnamed](https://github.com/rune-seregina/sys-140/assets/143445394/7da525db-bdcb-4871-8cb0-3b62ff4c5300) <br></br>
b.  <br></br>
![unnamed](https://github.com/rune-seregina/sys-140/assets/143445394/6d67ba0d-4558-4a89-a2d2-27ff14468e3a)  <br></br>
## 4. Create an instruction, which adds the contents of R00 and R01 and puts the result in R01.  <br></br>
a.  <br></br>
![unnamed](https://github.com/rune-seregina/sys-140/assets/143445394/f088319e-8ec7-45c5-a6a7-13953b96e311)  <br></br>
## 5. Snip and paste the result. <br></br>
![unnamed](https://github.com/rune-seregina/sys-140/assets/143445394/6ca8b8af-3f7f-44a4-a0ce-4fdb85256b9d)  <br></br>
## 6. Create a compare instruction, which compares values in registers R04 and R05 by placing two equal values in registers R04 and R05. <br></br>
![unnamed](https://github.com/rune-seregina/sys-140/assets/143445394/d122807d-0d4c-4c20-af04-eb1b6ef43a0b) <br></br>
## 7. Execute the above compare instruction. <br></br>
![unnamed](https://github.com/rune-seregina/sys-140/assets/143445394/91027cd9-e55f-4bec-9a40-5f55b7e17bc7) <br></br>
## 8. Which of the status flags OV/Z/N is set (i.e. box is checked)? <br></br>
Z, because the values in R04 and R05 are equal.  <br></br>
## 9. Change the values of the registers R04 and R05 manually. Run the comparison again. Which flag is checked now?  <br></br>
![unnamed](https://github.com/rune-seregina/sys-140/assets/143445394/d303cbb4-8665-479c-88c5-4c18bdc11642)  <br></br>
The N flag is checked because the value in R04 is larger than the value in R05. <br></br>
## 10. Create a program that adds the numbers in registers R00 and R01 and places the result in R02. You will notice how simple tasks require extra steps to manage memory. <br></br>
a. <br></br>
![unnamed](https://github.com/rune-seregina/sys-140/assets/143445394/a2fdb747-8a01-493c-a717-ffdb5b36162b) <br></br>
b. <br></br>
![unnamed](https://github.com/rune-seregina/sys-140/assets/143445394/9c674ab7-dda7-4a8c-836c-2c1f5fbb0c92)

***
# Lab Journal <br></br>
**Summary:** The purpose of this lab was to use a CPU simulator to observe how the processor moves and performs operations with data. This involved the manual input of processes and instructions. I got to see how the CPU performs the move, add, and comparison operations using values and data stored in registers. I also observed how even simple memory operations can involve multiple steps and more energy.

**Reflection:** I found this simulator a helpful tool in understanding the different parts of CPUs through a hands-on approach as I have only seen images of how it may look in the past. The lab instructions were easy to follow, except I found the instruction about changing the values of R04 and R05 a bit confusing as I think it should clarify that they should be set to two different values. Otherwise, all the additional comments within the instruction helped me follow what exactly I was simulating within the lab.
