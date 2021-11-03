If needed install dnf: yum install dnf

#DNF is a software package manager that installs, updates, and removes packages on RPM-based Linux distributions. It automatically computes dependencies and determines the actions required to install packages. ... DNF or Dandified yum is the next generation version of yum.

dnf install httpd in theory you should just be able to use yum install httpd but that didn't work in the lab

systemctl start httpd

Now you need to open up the firewall on the web server to allow http and https inbound

firewall-cmd --zone=public -- permanent --add-port=80/tcp

firewall-cmd --zone=public -- permanent --add-port=443/tcp

firewall-cmd --zone=public -- permanent --add-service=http #this may be redundant with opening port 80

firewall-cmd --zone=public -- permanent --add-service=https

firewall-cmd --reload

firewall-cmd --list-all
