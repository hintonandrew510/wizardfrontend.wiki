How to list running services

* systemctl list-units --type=service --state=active

Stop a service
* sudo systemctl stop sendmail

Disable a service 
* sudo systemctl disable sendmail