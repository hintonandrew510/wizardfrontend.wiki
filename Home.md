# # Server
 Godaddy server - wizard - 
 user wizard
 password Superman123#

***

IP 97.74.232.85
port 22 (ssh)

***

Configure Apache to Start on Boot
And then start Apache:
1. sudo systemctl start httpd
Be sure that Apache starts at boot:
1. sudo systemctl enable httpd
Other useful commands for Apache
To check the status of Apache:
1. sudo systemctl status httpd
To stop Apache:
1. sudo systemctl stop httpd


ProxyPass /license http://guldresourcewizard.com:8080/ProductLicense/
ProxyPassReverse /license http://guldresourcewizard.com:8080/ProductLicense/
ProxyPass /css/  http://test.example.com/css/
ProxyPassReverse /css/  http://guldresourcewizard.com:8080/ProductLicense/faces/javax.faces.resource

ftp://97.74.232.85 wizard Superman123#

http://97.74.232.85/phpMyAdmin
user = root


password = password

ssh wizard@97.74.232.85

https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-phpmyadmin-with-apache-on-a-centos-7-server

https://www.rosehosting.com/blog/how-to-install-an-ftp-server-on-centos-7/

godaddy user recovery name = wizardfrontend


UPDATE mysql.user SET drop_priv = 'N' WHERE user='root' AND host='localhost';
FLUSH PRIVILEGES;

https://codenvy.io/dashboard/#/ide/hintonandrew510/wksp-avuk


https://www.tutorialspoint.com/compile_java_online.php

http://97.74.232.85:8080/ProductLicense/

