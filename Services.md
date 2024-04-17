How to list running services

* systemctl list-units --type=service --state=active

Stop a service
* sudo systemctl stop tomcat9
*  sudo systemctl  status haproxy

Disable a service 
* sudo systemctl disable sendmail