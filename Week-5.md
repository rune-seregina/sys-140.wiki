# 09/25/23
## Secondary storage <br></br>
provides more and longer-term storage for data <br></br>
_primarily disks_ <br></br>

hard drive interfaces: SATA (popular), M2 (new), SCSI (servers) <br></br>
distributing data in storage elongates storage life  <br></br>

each disk platter is dividing into circular tracks, which are divided into sectors  <br></br>
read/write heads transfer data as electrical signals and read them as  a digital signal  <br></br>
seek time: time that the read/write head takes to move  <br></br>
latency time: time the disk takes to spin into position  <br></br>
disk bandwidth: bytes transferred over time  <br></br>
space on a disk is fragmented: organized into blocks, small data might waste space <br></br>
can prioritize speed or space management  <br></br>
![image](https://github.com/rune-seregina/sys-140/assets/143445394/95fca790-f910-4a2b-89a0-38e71ae22398)

SSD- must faster (elements of dynamic memory)  <br></br>
on SSD, overwriting is difficult (finite # of writes)  <br></br>
on SSD, limited space, limited speed, drive can fail and lose all data  <br></br>
failsafe? utilize RAID (multiple disks, safer data)  <br></br>
RAID 0 (striping): extending all disks for space (no security or backup)  <br></br>
RAID 1 (mirroring): data is written to 2 drives (limited space, but everything backed up)  <br></br>
RAID 10 (1+0): mirrored set of disks are striped  <br></br>
RAID 5 (striping with parity): blocks of data are placed on alternating drive, and a parity block is stored as well, however rebuilding is slow (XOR gates, operations are able to be reverted)  <br></br>

parity:  <br></br>
A B XOR P  <br></br>
0 0 xxx 0   <br></br>
0 0 xxx 0   <br></br>
0 1 xxx 1   <br></br>
1 0 xxx 1   <br></br>

parity keeps a key to keep data (3 spaces), vs mirroring which takes 4 (A, B, A1, B1)

RAID can be hot-swappable: pulled in and out of config as needed