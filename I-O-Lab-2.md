### Iotop running:
![image](https://github.com/rune-seregina/sys-140/assets/143445394/e4435215-2725-4f60-a583-207630395344)

### Iostat output:
![image](https://github.com/rune-seregina/sys-140/assets/143445394/155270ad-89f8-45c3-b962-ddeef8b611c2)

### Ioping output:
![image](https://github.com/rune-seregina/sys-140/assets/143445394/7da11a95-67e7-4d63-baa4-edeadc9fd709)

### Sysbench output: 
![image](https://github.com/rune-seregina/sys-140/assets/143445394/d0e259ea-f27f-445e-a5c3-6b18db791f24)
### What are your latency results?
![latency](https://github.com/rune-seregina/sys-140/assets/143445394/d8fd469f-c3e8-4fb3-8e98-9c44f2f12511)

# Lab Journal
### In this journal, explain how each test might help troubleshoot system performance.
Iotop test: Itop is used to monitor input and output (as explored in the lab) which includes which processes are experiencing the most input and output operations which can help optimize performance by understanding processes that are using a lot of power with these input and output operations. As states in the lab explanation, issues with disk throughput are common and the reasons behind this issue can be analyzed using this tool to troubleshoot the problem. 

Iostat test: Iostat displays statistics of i/o in devices or partitions. These statistics can provide useful insight on what factors are affecting the CPUs utilization and how to better manage that in the long-term, such as eliminating hardware waste when the system is spent in an idle state. The statistic nature of the command could be used to review history and help to diagnose any performance problems that are caused by inefficient i/o operations. 

Ioping test: Ioping measures i/o latency of disks. Latency is a gauge of speed and effieciency and speed of disks, and can provide insight on any disk-relating issues such as failures or slowdowns. The same way one would check a networks speed to see if there is maybe an underlying issue causing delays or slowness, they could use ioping to measure the latency of disk input and output. 

Sysbench test: Sysbench can check the i/o latency of RAM. It's capable of running simulations to test the latency of memory with different parameter specifications and can be used to analyze or find issues relating to the memory. 