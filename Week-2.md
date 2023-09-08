## 09/04/23

### Floating Point Notation (numbers with decimal points): <br></br>
like scientific notation but base 2 <br></br>
0.5 = 1 * 2^(-1)

### Signed and Unsigned numbers: <br></br>
![image](https://github.com/rune-seregina/sys-140/assets/143445394/17f43007-b822-45ad-838a-57f342b2c33e) <br></br>
sign bit dictates +/-, but will not add up correctly <br></br>

### Two's Compliment Arithmetic:<br></br>
_*allows correct operations with +/- sign bit_ <br></br>
the twos complement of 01100101 is 10011010+1 = 10011011: <br></br>
add compliment to another binary number instead of subtracting the original

### Shifting Values <br></br>
0010 --> 2 <br></br>
0100 --> 4 <br></br>
1000 --> 8 <br></br>
shifting 1 value = multiplying by 2

### Computer memory representation <br></br>
_*operating system is only binary_ <br></br>
![image](https://github.com/rune-seregina/sys-140/assets/143445394/dca4b535-8a4f-4ea6-8504-de4d9aec6f19)

## 09/07/23

### Operating systems <br></br>
#### File systems- manage how things are being written and read on the memory <br></br>
- read : move things from bigger memory > small memory > smaller memory > reads faster <br></br>
- write : involves searching for space to store data : can chop up and randomly write into empty spaces <br></br>
- delete : nothing is deleted until overwritten : if data is not written over it it can be recovered <br></br>
orphan file- file still living in the disk but there is no record of it <br></br>
data/file carving: operation of searching through the disk to recover orphan files

<img src="https://media.discordapp.net/attachments/568631245911621662/1149512935492825108/PXL_20230907_171726703.jpg?width=800&height=600">
