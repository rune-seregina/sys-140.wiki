# Processors <br></br>
### **Definitions:** <br></br>
**processor-** a central chip (32 or 64 bit) that determines the processing power of a computer: same thing as a CPU <br></br>
**bus-** electronic lines used to move data (1s and 0s) around inside a processor or to other chips<br></br>
> **internal data bus-** electronic lines inside the CPU <br></br>
> **external data bus- **electric lines that connect to devices outside the CPU- printers, keyboard, mouse, hard drive, etc<br></br>
>** bus speed-** speed at which data is being delivered using a particular bus on the motherboard <br></br>

**ALU (arithmetic logic unit)-** does calculation and comparison operations for the computer<br></br>
**registers-** high-speed storage before data is processed<br></br>
**control unit-** coordinates activities within the processor <br></br>
**i/o unit (input/output unit)-** manages data entering and leaving the processor<br></br>
**pipelines-** separate internal buses<br></br>
**clock speed-** speed of processors internal clock (in GHz)<br></br>
**cache memory-** very fast memory used to increase speed of processor operations<br></br>
**thread-** small piece of an application process that can be handled by an operating system???<br></br>
**HTT (hyper-threading technology)-** allows a single processor to handle 2 sets of instructions at the same time?<br></br>
**GPU (graphics processing unit)-** adapter processor within the CPU that allows for better video communication?<br></br>
**virtualization-** having one or more VMs on one computer. allows multiple operating systems ?<br></br>
**AGP (accelerated graphics point)-** bus interface for graphics adaptors?<br></br>
**PCIe-** point-to-point serial bus used for motherboard adapters ????<br></br>
**chipset-** the principal chips on the motherboard that work with the processor <br></br>
***

### **Bullet-notes:**<br></br>
* processor speeds _(CPU speed)_ are measured in gighertz, or billion cycles per second <br></br>
* number of bits processed at one time is known as register size - nowadays 64 or 128 bits<br></br>
* modern CPUs have 64 or 128 data bus lines operating at once- internal and external <br></br>
* different pipelines can be running different tasks at once<br></br>
* the instructions on how the CPU needs to operate is found in 1 of 3 places: <br></br>
_cache memory (fastest)_ <br></br>
_motherboard (main) memory (second fastest)_ <br></br>
_hard drive (slowest)_ <br></br>
* CPU throttling slows down the processor to prevent overheating
* multi-core processors combine multiple CPUs into a single unit, and have their own memory controller built in <br></br>
* CPU cooling is critical; ways to cool down CPU include:<br></br>
_heat sink: metal attached to processor or motherboard to allow heat to be transferred to and blown away_<br></br>
_fan_<br></br>
_thermal paste/pad: applied to processor or motherboard below heat sink for uniform heat dispersion_<br></br>
_liquid cooling: creates a circuit of liquid where the heat is transferred and released_<br></br>
* sizes of motherboards are known as form factors: ATX, micro-ATX, mini-ATX, nano-ATX, pico-ATX

### **Figures:**
![image](https://github.com/rune-seregina/sys-140/assets/143445394/5f4c3847-b7e0-43f6-917e-6f1b6a6acd1b)
![image](https://github.com/rune-seregina/sys-140/assets/143445394/4d38303a-1dcf-484c-a86d-5105433cec8b)

***
***
# Memory <br></br>
### **Definitions:** <br></br>
**RAM (random access memory)-** found on adaptors, can be changed, data goes away when power is removed, holds actively running applications, found on motherboards, stores part of OS<br></br>
1. **Dynamic RAM (DRAM):** less expensive, slower, data must be refreshed, most memory on motherboard is DRAM <br></br>
2. **Static RAM (SRAM)/ cache memory:** holds most frequently used data for the CPU, a small amount can be found in the processor <br></br>

**ROM (read-only memory)-** found on adaptors, cannot be changed, data stays when power is removed <br></br>
**parity-** a way of checking data accuracy, can detect 1 bit of error within data <br></br>
**ECC (error correcting code)-** verifies data through a mathematical algorithm, can detect up to 4 bits of error <br></br> 
**CL ([column address strobe] latency)-** the amount of clock signals that pass before the processor moves onto the next memory storage unit within the RAM <br></br> 
**virtual memory-** using hard drive space like RAM, since amount of hard drive space is dynamic <br></br>
**swap file / page file -** a piece of hard drive space used by applications like RAM
**flash memory-** a type of memory that stays even when computer is powered off

*** 

### **Bullet-notes:**<br></br>
* synchronous DRAM performs fast memory access and syncs up with the CPU clock signal to speed up memory access <br></br>
* using DDR (double data rate), data is transmitted on both sides of the clock signal
* each motherboard has a maximum amount of memory it can support
* dual-channel memory increases performance by created two paths simultaneously (triple/quad channeling also exists)
* installing over 4GB memory on a 32-bit system will result in, the data over 4GB will not be recognized
* also, buying memory faster than the motherboard does no good
* within the RAM, the CAS and RAS determine the cell that data is stored
* a lower CL means faster memory
* USB drives can hold up to 256GB

### **Figures:**
![image](https://github.com/rune-seregina/sys-140/assets/143445394/b1646c47-fd0b-40f0-872a-afc8ba6a8f33)
![image](https://github.com/rune-seregina/sys-140/assets/143445394/e9848b9f-67a4-4c09-9cf2-d4cbf85eb8dd)
