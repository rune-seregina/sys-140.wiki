# Linux Basics
* kernel- a piece of software designed to act as a layer between low-level hardware and high-level software, such as an operating system
* well-known linux distributions: debian-based linux computers named Ubuntu and Kali. red hat family: fedora
* terminal is heavily used in linux: UI is not strong/not meant to be used heavily

## basic linux commands:
* sudo (superuser do), runs a command as an admin
* pwd (path of current working directory)
* cd (change directory) 
* touch (create empty file)
* echo (write/save/tell) > directory (file)
* cat (concatenate/display), cat > filename.txt creates a new file, cat 1.txt 2.txt > 3.txt merges 1&2 into 3, tac filename.txt displays content in reverse order
* > to overwrite, >> appends
* ls (lists files and directories within current directory)
* mk (make directory)
* mv (move)
* cp (copy)
* rm (remove)

* find /home -name notes.txt (looks for a file called notes.txt within the home directory and its subfolders
* rmdir dirname (removes a directory)
* grep (finds a specific word by searching through all the texts in a specific file)
* | piping
* tail (display last 10 lines), tail -n (number), tail | grep
* head (display first 10 lines
* cut -d (cut with delimitator)
* history

* ~ home directory
* ~/mydirectory is going to yield to /home/<username>/mydirectory
* . is used for hidden files and directories 