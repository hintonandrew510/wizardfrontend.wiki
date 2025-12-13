How to list running services

* systemctl list-units --type=service --state=active

Stop a service
* sudo systemctl stop tomcat10
*  sudo systemctl  status haproxy

Disable a service 
* sudo systemctl disable sendmail


* Stop Firewalld
To temporarily stop the firewall, run the command sudo systemctl stop firewalld. 
* Disable Firewalld
To permanently disable the firewall, run the command sudo systemctl disable firewalld. 
* Check Firewalld Status
To verify the status of the firewall, run the command sudo systemctl status firewalld. The output should state that the service is inactive. 
* Mask Firewalld
To prevent other services from activating the firewall, run the command sudo systemctl mask --now firewalld. 

*netstat -antl | grep 443
*sudo journalctl -xe. view  service errpr