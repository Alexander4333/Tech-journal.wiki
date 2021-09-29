Linux File Permissions
***

Create a user:   1. sudo useradd username   #  -m option (before username) also creates a home directory
***

2.  sudo passwd username userpwd  #Need to create a password for the new user
***

1a.  Alternate sudo useradd -m username -p userpwd
***

* Create a group:    sudo groupadd groupname # creates a new group

* Add user to a group:   sudo usermod -a -G groupname username  # -a means appending

* See the users in a group:  grep groupname  /etc/group  # finds all the users in groupname

* Change the group on a file:  sudo chgrp groupname filename

* Change the group on a directory:  sudo chgrp groupname /directoryfull path

* Change the ownership of a file:  chown username  filename1 filename 2….

* Change owner ship of a group:  chown :group groupname
````
Change a file permission:  sudo chmod  filename 777   # changes all to rwx
````

		        sudo chmod  +rwx filename  or directoryname # applies to owner
		        sudo chmod  g-w  filename or directory name  # removes write from the group
		        sudo chmod o-wx filename or directory name # removes write and execute from user
		        sudo chmod  o-rwx  filename  #ensure no one but group members can see the file
		        sudo chmod o+rwx  *       #make change to every file you own in the directory
                        sudo chmod 600 filename      # makes it so only the own can read the file  rw-------
***


Questions for later research:  It seems like managing users manually won’t work for large networks, especially if it is a mixed Windows and Linux network.  There must be a way to force Linux to use the users and permissions in Active Directory.  Is that why companies pay for the commercial Linux instead of the freeware versions?
Other commands:
***

* ls -ld /directory                  #  lists the subdirectories of the directory you are in with permissions

			don’t forget each group gets a directory at root

* sudo -i
* su - bob		# become bob to check any changed permissions  done from root
* id		shows what groups you are in



