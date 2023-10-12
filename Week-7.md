* Use multiple cables, different frequencies, multiple channels, etc to send information faster 
* Buses- platform for transportation of information
* parallel data transmission (multiple simultaneous cables) - more bits than a serial transmission, effective for short distances
* serial data transmission: one cable, one bit at a time

communication methods:
* polling : constantly asking, "do you have any questions?" (problems: exhaustion)
* interrupt-driven : (problems: interrupts collide)
* memory-mapped : i/o devices write into memory space and the cpu checks it (problems: buffer overflows, access to memory out of ur control)
* direct memory access : package delivery system, controlling i/o but less prioritized
* channel i/o : special i/o processors  