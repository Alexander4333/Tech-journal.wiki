This is a good article for static ip in centos. [centos-static ip settings](https://linuxconfig.org/rhel-8-configure-static-ip-address)
***
nmtui                             - sets up the network address manually
***
useradd "**name**"                - adds a user
***
passwd "**name**" "**password**"  - adds a password for the user
***
usermod -aG wheel "**name**"      - gives admin mode for the user
***
cat /etc/passwd                   - lists out all the users on the system
***
Additional Useful Commands (from https://www.hostinger.com/tutorials/linux-commands)

1.	touch:  creates a blank new file  touch Myfile.txt  really useful in a script if you want a place to store some user input or command output.
2.	diff:  compares contents of two files line by line  diff Myfile.txt  Myfile1.txt.  Really good for version control.
3.	locate:  find any file  -i command makes it case sensitive  locate -I myfile.  Good for finding files when you can’t quite remember the name. 
***
 ## Like the Windows search command.
mv:  moves files but can also be used to rename
***

find:  like locate but lets you specify the directory.
***

df:  reports disk space usage in kB.  -m for megabytes
***

du:  how much storage a specific file or directory takes  du Myfile.txt
***

chmod:  change the permissions on a file.  
***

chown:  change the ownership of a file:  Useful if the owner of a file leaves the company and you need to transfer to the replacement
***

wget: download files from the internet
***

uname:  detailed information on your system
***

echo:  move data into a file   echo hello world >> hello.txt  (note the lack of quotes)
***


TAB key: auto fill the rest of a command or text
***

CTL-A move to beginning of a line
***

CTL-E move to the end of a line
***

CTL-Z pause a command
***

CTL C terminate a command
***

CTL-S freezes the terminal (useful if it is scrolling too fast)
***

CTL-Q unfreeze
***

To run multiple commands on a single line separate them by a semi-colon “;”
***

### If you don’t want the second to run if the first doesn’t complete successfully separate them by &&
