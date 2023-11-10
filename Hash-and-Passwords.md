### Deliverable-1: Run your bash script and take a screenshot of the result
![unnamed](https://github.com/rune-seregina/sys-140/assets/143445394/2b1f2fac-65b3-43ea-a42f-999981643f8f)

### Deliverable-2: Answer the questions:
#### a) How different are the hash values printed?
The printed hash values are very different, there is no recognizable pattern or similarities.
#### b) How many characters are there in an md5 hash value?
There are 32 characters in an md5 hash value.
#### c) Did adding salt values change the length of the hash values?
No, the hashes stayed the same length even with added salts. The salts only changes the characters of the hash.

### Deliverable-3: Use the credentials you have obtained from Ubuntu in the previous lab and identify 4 fields of the password section. 
$y = YesCrypt algorithm
$j9T = A configuration for YesCrypt algorithm
$ZpiEdWwwH/rpr3Q0y2y/X0 = Salt
$eGefR8p74YYapSgFfU8lw17K2VyXP2arkHjEuIszLK1 = Password

### Deliverable-4: Use the credentials you have obtained from Ubuntu in the previous lab and create your own perl script (similar to the one in the screenshot above) to print your own shadow entry.
![image](https://github.com/rune-seregina/sys-140/assets/143445394/ef8805ff-7de4-4859-895b-2e8728c3d946) <br></br>
![image](https://github.com/rune-seregina/sys-140/assets/143445394/a5f193b0-650d-4186-bf5e-f10dd71b8cf8) <br></br>
***
rseregina:$y$j9T$MbzmvOzVIWGPBanNAPZY/1$3wmNsA2Y51RWJLgT9j0Sf17JE/yEW/6jCjitms.gys4:19601:0:99999:7::: <br></br>
![image](https://github.com/rune-seregina/sys-140/assets/143445394/c32ec601-1fbe-4867-bc1d-9edd012efa61) <br></br>
Note: could not get passwords to match even when trying kali and ubuntu ):

### Deliverable-5: Run the same command for your own name and see how many passwords rockyou.txt has for your name. Share a screenshot of the results. Hint: “wc -l” counts
![unnamed](https://github.com/rune-seregina/sys-140/assets/143445394/21775cf8-2556-455d-989a-8a1e6951d4d3) <br></br>
![unnamed](https://github.com/rune-seregina/sys-140/assets/143445394/c1d2fef0-37ea-49e7-9111-7a84c00a10c9)

### Deliverable-6: Screenshot of hashcat successfully cracking the password.
![unnamed](https://github.com/rune-seregina/sys-140/assets/143445394/d6ff5151-3ffc-4422-8b84-b2baeb78ad15) <br></br>
![unnamed](https://github.com/rune-seregina/sys-140/assets/143445394/62df4df6-75d4-4468-9ad7-9748d260495b)


