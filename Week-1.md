# Week 1 Notes

## 08/31/23
### Ip Addr
IPv4 - XXXX XXXX XXXX XXXX XXXX XXXX XXXX XXXX : known as a /25 network <br></br>
4 portions (sets of 8)<br></br>
XXXX XXXX - max number is 255 for each portion <br></br>

[XXXX XXXX XXXX XXXX XXXX XXXX] / XXXX XXXX : known as a /24 network <br></br>
[XXXX XXXX XXXX XXXX XXXX XXX] / X XXXX XXXX : known as a /23 network : max 510 computers, always doubles <br></br>
ex: to fit 32, break here XXXX XXXX XXXX XXXX XXXX XXXX XXX / X XXXX [32, 16, 8, 4, 2, 1]

### Hexadecimal
_*notation = 0x_
0-9, A-F (A=10, F=15) --> 16-base <br></br>
2       D <br></br>
(16s)(ones) = <br></br>
2*16 + 1*13 = 45

### Memory
![image](https://github.com/rune-seregina/sys-140/assets/143445394/6d07580a-f4e8-445d-8180-e9755e629a95)

**Internal** <br></br>
Bytes - Register: smallest, fastest memory <br></br>
MB - Cache Memory <br></br>
**External** <br></br>
64 GB - RAM <br></br>
14 TB - Hard Disk <br></br>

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
_*operating system is only binary_
![image](https://github.com/rune-seregina/sys-140/assets/143445394/dca4b535-8a4f-4ea6-8504-de4d9aec6f19)
