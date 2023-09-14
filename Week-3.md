# 09/11/23<br></br>
## CPU:<br></br>
* stores data, moves data, compare data, arithmetic operations, basic operations of data <br></br>
* operates with pulses (of electricity) into the next units, fast information travel 
* pulses generate from the clock 
* frequency: how many signals to send per unit time
* more frequency = more communications = more information per unit time
* too high frequency = overheating
* hashes: calculations that require the processor to do work
* threads: performed simultaneously by the processor; number of simultaneous operations. more threads = higher speed but higher load on CPU

### Inside a CPU <br></br>
![image](https://github.com/rune-seregina/sys-140/assets/143445394/0e47f9fe-d153-42f6-8ab5-6eeeffbd57ed) <br></br>
-ALU : arithmetic and logical operations <br></br>
-registers : memory slots in the processor that store data for special lookup  <br></br>
steps: instruction fetch, instruction decode, operant fetch, execute, store  <br></br>
_*each one pulse... one operation takes 5 cycles_  <br></br>
process 1, process 2, process 3, etc.. all can be running at once in different steps  <br></br>
_* eg. 2 processes take 6 cycles_  <br></br>
- registers
- L1, L2, L3 cache
- RAM
- Disk Storage  <br></br>

faster as you go up, reg-disk is dynamic memory, and disk storage is static memory

### Registers  <br></br>
-register format is different for different processors   <br></br>
-general purpose and special purpose registers <br></br>

### Processors  <br></br>
work so fast that multiple operations are seemingly continuous, but:  <br></br>
0.01 seconds music  <br></br>
0.05 seconds typing  <br></br>
0.06 seconds grammar check  <br></br>
how is this prioritized? operating system  <br></br>

# 09/13/23
## Additional Processor info <br></br>
Flag system: flags are trackers, will flag things to check conditions. <br></br>
![image](https://github.com/rune-seregina/sys-140/assets/143445394/811ccd08-fff5-4023-9d38-6f95503bd7fd)
