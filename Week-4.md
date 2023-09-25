## Processes
a process is a program instance handled by the CPU (the processor) <br></br>
resources needed at startup: <br></br>
* time from processor
* memory space
* i/o devices
* files

OS must <br></br>
* process creation and termination
* provide necessary resources
* control process progress
* process scheduling 
* process switching
* interrupt/exception handling
* support interprocess dialogue 

5 states a process can be placed into: <br></br>
1) executing: has control of the CPU and is running <br></br>
2) waiting: is ready to run but needs to wait for the CPU to finish smth <br></br>
3) blocked: waiting on i/o (waiting on the world) <br></br>
4) suspended: process can run but OS chooses not to run it (ex waiting on another process <br></br>
5) ready: can run, but hasn't been allocated CPU time (OS hasn't put it in) <br></br>
processes will move states throughout their execution

Process tables or Process Control Blocks (PCB) keeps track of process states <br></br>
PCB entries must include: <br></br>
* process state
* process id 
* program counter
* CPU register values
* memory management info
* i/o status info
* list of open files
* processor scheduling info

## Process scheduling 
* increasing CPU usage/less time wasted
* maximize throughput
* maximize overhead (% processor) 
* balance resource use (utilization vs response time)
* enforce priorities 
* avoid indefinite postponement
* degrade gracefully under stress
* be predictable 