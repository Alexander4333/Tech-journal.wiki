TCP View

TCP View allows you to look at the TCP and UDP connections or streams that have been run on your system. It also allows you to look at the process name and ID associated with the connection on your end. The application is different from Wireshark because it shows more low-level information such as which process is using the open socket. That is very, very valuable information. For every open port and process on your computer, you want to know the process that has it open and the path to the process (where the executable exists on the disk).

**Preparation**

Download TCP View from the Sysinternals website

Run TCP-View with administrative rights and answer these questions and post your results to your GitHub page for this lab.

SUBMISSION: Find the connection which has sent the most bytes and identify the following:

Process Name **Chrome.exe**

Path to where the executable exists (include the path and explain what tools were used to find it)

C:\Program Files (x86)\Google\Chrome\Application\chrome.exe **i double clicked on the process name in TCP view**

Process ID **16940**

Protocol **UDP**

Remote Address **None** 

Remote Port **None** #other instances showed Port 443 "https"

Approximate Bytes Sent  **180,000**

Approximate Bytes received** 105,000**

Include all of this information in your lab submission.

WhoIs

**Preparation**

Download Whois from the Sysinternals website

WhoIs is a mature Internet program (typically Unix) that uses the DNS to lookup information about a domain name.

Open cmd.exe as an administrator and run whois64 champlain.edu.

**SUBMISSION: Find the following in your Champlain whois query:**

**Name of Administrative Contact** **Chris North**

**Email of Administrative Contact** **cnorth@champlain.edu**

**Name of Technical Contact** **Wayne Buttles**

**Phone number of Technical Contact** **+1.8028655432**

**Primary Name Server**  **NS1.BURLINGTONTELECOM.COM**

**When the Domain Name expires** **31-Jul-2021**

Post your results to your GitHub page for this lab.

SUBMISSION: Run whois on a site you frequently use. Submit the same information as above.


whois unisonleague.com



**Name of Administrative Contact** **takao hayashi**

**Email of Administrative Contact** ** kanri@a-tm.co.jp**

**Name of Technical Contact** **takao hayashi**

**Phone number of Technical Contact** ** +81.527475550**

**Primary Name Server**  **dns-b.iij.ad.jp**

**When the Domain Name expires** **2021-09-05T05:25:53Z**



