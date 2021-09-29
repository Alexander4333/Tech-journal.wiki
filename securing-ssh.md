Disabling Root SSH on a Linux Server
***

Background:   With a large number of linux servers in a network it is not possible to individually log into all of them.  So SSH access from a single server (sometimes called a bastion host) is needed.  When I do that I want to disable direct SSH access to root to improve security.  It might also be good to have a firewall in front of the linux servers to force all SSH to come only from the bastion host.
***
````
1.	 Make sure you have an admin account on the server to be disabled.  If I don’t…
a.	adduser alex.brown-adm  # this is the account to SSH into
b.	usermod -a -G admin alex.brown-adm
c.	id admin (to make sure it’s in the user group)
d.	passwd admin
e.	echo ‘admin ALL=(ALL) ALL’ >> /etc/sudoers
i.	The /etc/sudoers file controls who can run what commands as what users on what machines and can also control special things such as whether you 
````
***

need a password for particular commands. The file is composed of aliases (basically variables) and user specifications (which control who can run what).  See https://help.ubuntu.com/community/Sudoers
***
````
f.	make sure you can ssh into admin from a different server before disabling root
2.	On the server to be disabled
a.	vi /etc/ssh/sshd_config
b.	set #PermitRootLogin no
c.	exit vi :wq
d.	sudo systemctl restart sshd.service
````
***

Now you should be able to ssh into admin and then su – to root
