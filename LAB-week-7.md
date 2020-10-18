lab 

**Process Explorer**

**1. Which process (other than System Idle) is using the most CPU? (Click on the CPU tab to sort by the most used)  How much is it using?** 
**NOTE: This will change in real-time so use whatever is showing up the most often.**
**NOTE: System Idle Process is **not** a real process.  It is how idle your Processor is on the system.**
the process thats eating my cpu is rsengineHelper.exe its eating 11 to 12 percent 


**2. Which Process is using the most memory (Private Bytes and Working Set combined)? How much of each?**
MsMpEng.exe is using 2.2 GB private Bytes and .884 GB working set 
MsMpEng is a Microsoft anti virus service  


**3. What are “Private Bytes” and “Working Set?”  How are those relevant to the question in this assignment?**
private bytes is how much you're allocating vs how much physical memory (RAM) you're actually using. private bytes is not limited to RAM. some can be offloaded to disk. its also good for finding memory leaks and sometimes malware can be a memory hog 
https://stackoverflow.com/questions/1984186/what-is-private-bytes-virtual-bytes-working-set


**CITE the source(s) where you found the response to the question above.**

**4. What options does Process Explorer offer that Task Manager does not?**
can run at login
can send hashes to virustotal.com
allow only one instance 
can create memory dumps
can show process tree 
these are just a few. in general  this is a far more powerful tool than task manager.



