### Deliverable-1: Screenshot similar to the one above, showing access to the default apache2 page (with IP address showing at URL).
![image](https://github.com/rune-seregina/sys-140/assets/143445394/a5f1b7e1-cfe3-4a0f-a498-acad2b033164)

### Deliverable-2: Screenshot similar to the one above, showing access to your web page (with IP address showing at URL).
![image](https://github.com/rune-seregina/sys-140/assets/143445394/e650c424-cbea-40b7-9e2c-8d3e07786d3f)

### Deliverable-3: Screenshot similar to the one above, showing access to your web page with bash script and curl.
![image](https://github.com/rune-seregina/sys-140/assets/143445394/711bf72d-b7ce-48a3-bbc2-02a77b3a721f)

### Deliverable-4: Screenshot similar to the one above, showing 5 last logs created by curl access.
![image](https://github.com/rune-seregina/sys-140/assets/143445394/211df9e1-1c5e-4ffa-bbcc-53ec6a477ea4)

### Deliverable-5: Screenshot of logs filtered to display only the browser access and not curl.
![image](https://github.com/rune-seregina/sys-140/assets/143445394/3d0f68d9-c7be-46a0-a1e4-a7e96c68d137)
![image](https://github.com/rune-seregina/sys-140/assets/143445394/12197245-2e64-44fd-bda5-de19b3cabf64)

### Deliverable-6: Screenshot that shows the logs similar to the one above with your own trim command.
![image](https://github.com/rune-seregina/sys-140/assets/143445394/72321811-ba5a-4722-b27f-51a274d11dd7)

# Lab Journal
### 1) What is bash, how is it used
Bash is a tool within Linux that stands for "Bourne Again Shell". A shell is a program that provides access to the components of the operating system. Bash is the way to run commands within a Linux terminal. It can be useful in every day use, such as creating and deleting folders and files, backing up folders and files, opening applications as root, checking system or device performance, and other uses. Bash is also a scripting language, as seen in the lab! It supports variables, if statements, functions, and other forms of scripting. All in all, bash is an extremely useful command language interpreter within Linux with many uses. 

### 2) What is curl, how is it used
Curl is short for "client URL" and is the tool that transfers data to a server/URL. Since it is designed to work without user interaction, it is useful for automation. Other common uses for curl include downloading files to the internet, endpoint testing, debugging, and error logging. When running "curl" followed by a URL, it allows you to see the HTML contents of that URL. There are numerous protocols for data transfer using curl. For example, there is a flag for validating a website's certificate. When dealing with servers, curl is useful for testing or gathering information about them.

### 3) Where is apache2 logs and what do they record
Apache2 logs are found in the directory /var/log/apache2. These logs record all activity on a server. There are different mechanisms for logging that cover the initial process, URL mapping, final resolution of connection, and any errors within the process. The types of logs found in apache2 include error, per-module, and access. These logs can be piped into a file to more easily view logs within a specific criteria. The logs can be used to troubleshoot and find irregularities within a server to detect any threats. 

### 4) How can scripting (bash scripts) help analyze apache2 logs
Bash scripting allows for the piping of apache2 logs in order to view logs with a specific key word, time, or IP address. Through filtering logs, it becomes a lot easier to view what may be going wrong in a system. The piping mentioned above is also done to bash scripting if these logs are to be saved within another file. The analysis of these logs would be extremely difficult if bash scripting did not exist to narrow options down by a variety of criteria. 

### 5) What are some of the open source apache log analysis tools, introduce a few and discuss their features. 
Splunk was an open-source apache log analysis tool that later became the first commercial log centralization tool. Splunk has tools such as data visualization, viewable metrics from apache logs, real-time search, real-time monitoring and reporting, among others. If you have a lot og logs to be analyzed, Splunk can be a powerful tool. 
GoAccess is a completely free and currently open-source program that also provides real-time log analysis and data visualization. It has an easy-to-read dashboard and can parse apache logs without additional configuration. It can also work on the terminal to see log data via command line. 