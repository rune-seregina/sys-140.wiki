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


***
***
# Storage <br></br>
### **Definitions:** <br></br>
**SSD (solid state drive)-** storage devices that hold DRAM or nonvolitile flash memory (no moving parts)<br></br>
**NAND flash memory-** a technique of SSD where memory is retained even when the device is powered off<br></br>
**IDE/ATA(integrated drive electronics/AT attachment)-** an interface that supports internal device storage (mostly for in-home computers)
**SCSI (small computer system interface-** a version of IDE commonly found in network servers
**SATA (Serial ATA)-** a point-to-point bus where each device has one connection back to the controller, bits are sent one by one
**PATA-* a 40-pin bus that connects a hard drive to an adapter or the motherboard to transmit 16-bits of data at a time (2-3 connectors)
**partitioning-** allows a drive letter to be assigned to one or more parts of a hard drive to allow the drive to accept data from the OS <br></br>
**logical drives-** a division of an extended partition that is assigned a letter <br></br>
**system partition-** holds hardware specific files needed to load the operating system <br></br>
**boot partition-** contains the operating system <br></br>
**file system-** determines how data is stored on a drive <br></br>
**RAID drives (Redundant array of independent disks)-** allows reading and writing from multiple hard drives for more storage, better performance,  and fault tolerance <br></br>
**disk cache-** a portion of RAM set aside to speed up hard drive operations

***

### **Bullet-notes:**<br></br>
* data is often stored in  <br></br>
-optical media, flash media, and magnetic media (hard drives), <br></br>
-data storage servers <br></br>
-the cloud <br></br>
* hard drives store more data than flash drives, come in different sizes, and mounted inside the computer case or externally 
* traditional magnetic hard drives have platters (metal surfaces that hold data on both sides, read/write heads floating without touching the plate's surface, and motors to turn the platters and heads)<br></br>
* benefits of partitioning: <br></br>
-having different subunits of the hard drive (C:, D:) <br></br>
-organizing the hard drive to separate and support multiple operating systems <br></br>
-applications, and data, providing data security by allowing ease of backup and protection of data partitions <br></br>
-using the hard drive to the fullest capacity <br></br>
* fault tolerance is the ability to function after hardware or software fails

### **Figures**  <br></br>
![image](https://github.com/rune-seregina/sys-140/assets/143445394/3d3c6592-cc59-44fa-a0d9-7e3959c930d8)

***
***
# **Computer Design and Troubleshooting** <br></br>

### **Definitions:** <br></br>
**intermittent device failure-** sporadic or irregular problems occurring with a faulty device (one of the hardest things to troubleshoot)
***

### **Bullet-notes:**<br></br>
* Different computer uses need different components, ex:
* 1) a graphic design computer would need: power processor(s), maximum RAM, large/dual displays, large capacity drives, quality mouse/input device
* 2) a gaming computer would need: power processor(s), high-end video cards, high-end speakers, high-end cooling, large RAM, large/dual display, quality mouse, quality headphones
* 3) virtualization workstation: maximum CPU cores, maximum RAM, multiple fast/large capacity hard drives, possible NAS
* Within motherboards, the following should be considered: motherboard form factor, chipset, CPU size, RAM, number of I/O ports, BIOS
* Within power supply, the following should be considered: power for video cards, form factor, total wattage, quietness, surge protection, cable management, outside design, cover removal
* Within substorage, the following should be considered: internal connectivity, internal power, storage technology and speed
* Within mobility design, the following should be considered: video, touchscreen, integrated microphone and camera, flash media
* Troubleshooting steps:
* 1) identify the problem
* 2) establish a theory of probable cause
* 3) test the theory to determine the cause
* 4) establish a plan of action to resolve the problem/implement the solution
* 5) verify full system functionality/implement preventative measures
* 6) document actions. findings, outcomes

### **Figures**  <br></br>
![image](https://github.com/rune-seregina/sys-140/assets/143445394/26d147e6-013c-44fe-a28a-b3bba00c2c7d)

***
***
# **Networking** <br></br>
### **Definitions:** <br></br>
**network-** two or more devices that are able to communicate with each other and share resources  <br></br>
**PAN (personal area network)-** network of personal devices that communicate in close proximity  <br></br>
**LAN (local area network)-** network of devices in a single area (eg. room, home, building), commonly ethernet  <br></br>
**MAN (metropolitan area network)-** connectivity within a city (eg. multiple connected college campuses within a city), wireless or fiber-optic cables <br></br>
**WAN (wide area network)-** network of LANs on a larger scale (eg. two remote locations that have a connectivity as part of a company network)<br></br>
**WLAN (wireless LAN)-** a wireless network with an access point connected to some wireless devices. can be short range (eg. bluetooth) or wider coverage <br></br>
**WWAN (wireles WAN)-** wireless connectivity for a large geographic area <br></br>
**server-based network-** a type of LAN in which users log into a server from a workstation (controlling computer) that authorizes the user and allows them access to the correct resources <br></br>
**domain-** a Windows server-based network (logins, file storage) <br></br>
**workgroup/homegroup/home network-** windows computers in a peer-to-peer network; no centralized server or authentication, smaller number of devices <br></br>
**ethernet-** a type of LAN in which each network device connects to a central device <br></br>
**fiber-optic media-** networking cable that carries data via light pulses, handles most amount of data with least data loss <br></br>
**(default) gateway-** IP address assigned to a network that a packet gets sent to if it is addressed to a remote network

### **Bullet-notes:**<br></br>
* hub vs switch: hubs broadcast data to all ports, switches keep a table of addresses and only sends data out to the specified port, avoids collisions
* copper cables (UTP, STP, coaxial) cables are usually used when cabling ethernet 
* the TCP/IP (transmission control protocol/internet protocol) protocol suite is the most widely used network protocol in networks, required for accessing the internet
* MAC address vs IP address: MAC is unique for every computer on the network, on the chip (layer 2). IP is a more organized way of addressing a computer (layer 3). IPv4 for LAns and IPv6 for corporate or service providers  
* legacy system is the term for a computer or part of a computer that is outdated and needs to be replaced or updated

### **Figures**  <br></br>
![image](https://github.com/rune-seregina/sys-140/assets/143445394/5a3ad91c-060c-4fc4-a746-a414bd8d1fad)
![image](https://github.com/rune-seregina/sys-140/assets/143445394/4bfee593-847f-4a43-923b-27e9c8ebb369)

***
***
# **Scripting/Command Prompt Basics** <br></br>
### **Definitions:** <br></br>
**cd-** change directory, followed by directory 
**dir-** lists all files and subdirectories within current location<br></br>
**/?-** lists available switches for a command<br></br>
**md-** make directory, followed by directory name (within current directory) OR followed by full path+new directory<br></br>
**rd-** remove directory, followed by name if within the correct directory OR full path of directory to be removed (must be empty)<br></br>
**del-** delete file (not directory), followed by file name if within the correct directory OR full path of directory to be removed<br></br>
**type-** displays the contents of a .txt or .bat file<br></br>
**copy-** creates a duplicate of a file (copy source target)<br></br>
**xcopy-** copies and backs up a file or directory<br></br>
**robocopy-** copies a directory, all its contents, all its subdirectories, all its attributes<br></br>
**attrib-** sets, removes, or shows an attribute to a file or directory (read-only, archive, system, hidden)<br></br>
**bootrec-** used from system recovery to repair and recover from hard drive problems<br></br>
**chkdsk-** "check disk", checks disk for a variety of errors<br></br>
**cls-* "clears", clears ths screen<br></br>
**diskpart-** "disk partitions", manage disk partitions<br></br>
**ipconfig-** "IP configuration", shows all information related to network adaptor<br></br>
**nbstat-** displays relevant statistics about TCP/IP connections<br></br>
**nslookup-** dresolves a DNS query and is used to troubleshoot DNS issues<br></br>
**ping-** tests connectivity to a remote device

### **Bullet-notes:**<br></br>
* The starting point for all directories is the root directory
* files are kept in directories (folders) or in the root directory
* two files with the same name cannot exist under the same directory

