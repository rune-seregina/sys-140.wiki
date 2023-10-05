### Following the process above, make a task that launches Wordpad at a specified time in the future. You will be waiting for it to launch so make it just a few minutes. You can edit the task if you miss it.
![image](https://github.com/rune-seregina/sys-140/assets/143445394/2a5bd753-ea2a-44c2-ba5b-4305061c68aa)

### Screenshot of Wordpad running as a task in Task Scheduler: 
![image](https://github.com/rune-seregina/sys-140/assets/143445394/e754842a-cff2-499a-a34e-3a3b75445490)

#### Quit Wordpad.
#### Refresh the “Display All Running Tasks” dialog box by clicking the “Refresh” button.
### Screenshot of Wordpad now not running as a task in Task Scheduler:
![image](https://github.com/rune-seregina/sys-140/assets/143445394/f00f353a-0556-4a59-b655-8b019dceaff5)

#### Create a view to show Application Errors by doing the following:
#### Select the most recent event.
### Screenshot the event and its details:
![image](https://github.com/rune-seregina/sys-140/assets/143445394/cb92ce8f-26c7-4d8d-a894-5c8977899d5e)

#### Create a new Custom View and choose the correct Event Level and Event Logs and then name it SecurityWeek. 
![image](https://github.com/rune-seregina/sys-140/assets/143445394/09adeb6e-b694-443f-96de-23cb6f7fcdd6)

### Create any other custom view that you think might be useful and describe what it shows:
The description of the "Warning" option in Event Manager describes "events that are not necessarily significant, but may indicate a possible future problem." Within the system, if anything goes wrong, it would be helpful to look at events that have gone wrong in the past and if they have any correlation to the issues being faced. 
### Screenshots supporting description:
![image](https://github.com/rune-seregina/sys-140/assets/143445394/d084d0a8-b345-4411-8c2a-b3ab63099bb8)
### Screenshot of your Custom View results:
![image](https://github.com/rune-seregina/sys-140/assets/143445394/6a8faa2a-0be2-4dd3-98b8-0e0d68c0ac2a)

# Lab Journal
### Lab Journal Question #1: Explain how someone might use the Task Scheduler maliciously.
If someone is able to access task manager on someone's computer, they could do a couple things. They could schedule a lot of disruptive tasks on the person's system that seem to be coming out of nowhere and that they do not know how to stop. If task manager has a delete functionality, they could also harm someone's files and data by having a task that automatically deletes files. They could also have a malicious executable that runs when the user tries to access something specific or when they start up their computer. 

### Lab Journal Question #2: How might the Event Viewer be useful when investigating a security incident?
The Event Viewer app gives valuable insight on many types of system events and even categorizes them so a user can investigate a particular component of the system or type of event or issue. A good way of using it to investigate a security incident would be to select the "Security" option and then the part of the system that was compromised. The application would then tell all the information that it logged during the appropriate time and hopefully give an explanation for the incident. 