## Part 1: Examining the Processor on current desktop  <br></br>
### What is the clock speed of the processor?  <br></br>
Clock speed: 1.11 GHz <br></br>
### What are the cache sizes and what caches are on this CPU? <br></br>
L1 cache: 384 KB <br></br>
L2 cache: 1.5 MB <br></br>
L3 cache: 12.0 MB <br></br>
![image](https://github.com/rune-seregina/sys-140/assets/143445394/422c2553-e895-4e55-a158-e0f2d02bfc5e)

### What is the maximum amount of RAM that this processor can address? <br></br>
64 GB<br></br> 
## Part 2: CPU Utilization Experiment <br></br>
### List the percentage of utilization at each as well as the speed in hashes per second.<br></br>
1 thread,  25.0 CPU%,  132 H/s <br></br>
2 thread, 44.3 CPU% , 249 H/s <br></br>
3 thread, 64.5 CPU%, 342 H/s <br></br>
4 thread, 86.2 CPU%, 406 H/s <br></br>
5 thread, 94.1 CPU%, 416 H/s <br></br>
6 thread, 96.8 CPU%, 438 H/s <br></br>
![image](https://github.com/rune-seregina/sys-140/assets/143445394/0ce37d11-b46b-4644-98f2-3f1a485f26e3)

### How many threads did it take before you reached 100% CPU Utilization? <br></br>
It took 6 threads to reach 100% CPU utilization. <br></br>
### Increase the number of threads past 100% utilization. Does the speed increase? Speculate about why this might be. <br></br>
No, the speed does not increase. The CPU can only work to it's maximum capacity and not more, so it just works to it's highest speed and the speed cannot increase past it's limit.
### Now, do this same experiment while watching YouTube. <br></br>
1 thread,  29.9 CPU%,  127 H/s <br></br>
2 thread, 53.3 CPU% , 246 H/s <br></br>
3 thread, 73.3 CPU%, 333 H/s <br></br>
4 thread, 87.3 CPU%, 386 H/s <br></br>
5 thread, 98.9 CPU%, 413 H/s <br></br>
![image](https://github.com/rune-seregina/sys-140/assets/143445394/8ca3ed8a-5834-4f27-b53e-e3ccfbc8740e)

### Did the YouTube video impact the CPU utilization? By how much? <br></br>
The CPU percent when the YouTube video was playing was 5.72% higher on average than without the YouTube video playing, when the number of threads stayed the same. It took one less thread for the CPU to reach 100% when the YouTube video was playing. <br></br>
## Part 3: Research Question <br></br>
### Pick any smartphone or game console, or device you know has a CPU and research its specs online. <br></br>
What is the device: Google Pixel 6 <br></br>
Clock Speed: Google Tensor G1; 2.8 Ghz <br></br>
Cores: Octa-core (2x2.8 GHz Cortex-X1 & 2x2.25 GHz Cortex-A76 & 4x1.8 GHz Cortex-A55) <br></br>
Cache: 8 MB system cache and 4 MB CPU L3 cache

Sources: https://support.google.com/pixelphone/answer/7158570?hl=en#zippy=%2Cpixel , https://www.phonearena.com/news/Googles-Tensor-explained-Core-Pixel-features-amplified_id134064#:~:text=The%20Google%20Tensor%20is%20an,running%20at%201.8GHz%20max , https://en.wikipedia.org/wiki/Pixel_6 , https://www.notebookcheck.net/Google-Tensor-SoC-in-Pixel-6-series-features-two-Cortex-X1-cores-and-20-core-GPU-along-with-4-MB-L3-cache-built-not-to-win-benchmarks-but-to-deliver-experiences.574028.0.html <br></br>
### Which specifications seem to differ the most from desktop CPUs we have looked at? Do they seem almost the same or very different? <br></br>
The clock speed seems to be a lot higher, but the Pixel 6 has less cache. The desktop CPU has 6 cores while the Pixel 6 has 8. The cache situation probably means that the two run their processes differently. <br></br>
## Part 4: CPU Utilization Experiment <br></br>
### How might the Celeron CPU be preferable to a Xeon when used in a tablet? Use one specific example of a specification and explain why it makes the Celeron better when used for a tablet computer. <br></br>
While the Xeon CPU has more cores, the Celeron CPU has performance-cores and efficient-cores so that the tablet will run smoothly. Also, the Xeon CPU has 60 MB cache while the Celeron CPU has 8 MB cache which is more appropriate for a tablet to run without overheating.  <br></br>
### The Xeon CPU is more powerful which is why it's used for servers. Choose two specifications that indicate that the Xeon has more resources available to it by comparing Xeon vs. the Celeron features: <br></br>
1. The Xeon has 24 cores while the Celeron has 5 cores. <br></br>
2. The Xeon has a maximum memory size of 4TB while the Celeron has a maximum memory size of 64 GB.

# Lab Journal
**Summary:** In this lab, I learned about threads and CPUs, and experimented with a CPU stress test to determine how many threads would create 100% CPU utilization. A second part of the experiment involved running the CPU stress test alongside watching YouTube to calculate how much CPU % YouTube takes to run. Then, I did some independent research to gain insight on different types of processors for different machines. 

**Reflection:** This lab provided helpful insight to the lecture's content and terminology. The only slightly confusing part was the fluctuating CPU % when looking at task manager, because I wasn't sure which number I should use in my lab. I also am not sure how accurate my responses for parts 3 and 4 are, but I think trying to learn more about the processors was still informative. Overall the lab was clear in it's instructions and a helpful expansion upon the lecture.