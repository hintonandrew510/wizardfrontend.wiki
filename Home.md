https://devspaces.apps.sandbox-m3.1530.p1.openshiftapps.com/andrewalexanderhinto/wizardfrontend/3100/
*****
apache-tomcat-9.0.80
*****
mysql --host=db-mysql-nyc1-75629-do-user-13210603-0.b.db.ondigitalocean.com --user=license --port=25060 --password=AVNS_mOUXndVvrMMxFzVCCPH license
*****
mysqldump --host=db-mysql-nyc1-75629-do-user-13210603-0.b.db.ondigitalocean.com --user=license --port=25060 --password=AVNS_mOUXndVvrMMxFzVCCPH license > database_name.sql

*****
select address, emailaddress,start_date,end_date from contact where address = 'tfinley@dbcradio.com';
*****
ALTER TABLE contact MODIFY start_date TIMESTAMP;
ALTER TABLE contact Modify column start_date varchar(10);  
*****
Google server user 21243086  password Wizardfix1
****
https://uptimerobot.com/dashboard#newMonitor hintonandrew510@gmail ahinton321
***
Google cloud mysql database
*https://console.cloud.google.com/sql/instances/wizard/connections/networking?project=notional-access-370914
*google account hintonandrew510@gmail.com

*test database connect nc -z -w1 35.184.42.189 3306
*echo X | telnet -e X 35.184.42.189 3306
*mysql -u license -h 35.184.42.189 -p license
***
cron jobs /etc/cron.daily database 
/home/wizard

start database server 
sudo systemctl start mariadb.service
sudo systemctl stop mariadb.service
sudo systemctl status mariadb.service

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

***
* show logs
* tail -n 40 /opt/tomcat/logs/catalina.out

***
The following method is the most effective way to force git pull:


* git fetch origin master
* git reset --hard origin/maste
* git fetch origin master
* git reset --hard origin/master
***



***
ftp://97.74.232.85 wizard Superman123#

http://97.74.232.85/phpMyAdmin
user = root


password = password

ssh wizard@97.74.232.85

https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-phpmyadmin-with-apache-on-a-centos-7-server

https://www.rosehosting.com/blog/how-to-install-an-ftp-server-on-centos-7/

godaddy user recovery name = wizardfrontend

***
UPDATE mysql.user SET drop_priv = 'N' WHERE user='root' AND host='localhost';
FLUSH PRIVILEGES;
***
https://codenvy.io/dashboard/#/ide/hintonandrew510/wksp-avuk


https://www.tutorialspoint.com/compile_java_online.php

http://97.74.232.85:8080/ProductLicense/

http://97.74.232.85:8080/webmarket-0.0.1/index.html

http://97.74.232.85:8080/scr/index.html (user = test@aol.com password = t) 

https://www.guldresourcewizard.com:8443/scr/index.html (user = test@aol.com password = t) 

http://www.guldresourcewizard.com:8080/scr/index.html (user = test@aol.com password = t) 

***
create keystore
1. Guld Resource Group and System  changeit password

1.1 keytool -genkey -alias guldresourcewizard -keyalg RSA  -keystore /opt/cert/guldresourcewizard.keystore
1.2 sudo keytool -certreq -keyalg RSA -alias guldresourcewizard -file guldresourcewizard.csr -keystore /opt/cert/guldresourcewizard.keystore

2. keytool -genkey -alias guldresourcewizard -keyalg RSA -keystore guldresourcewizard.keystore
3. keytool -certreq -keyalg RSA -alias guldresourcewizard -file guldresourcewizard.csr -keystore guldresourcewizard.keystore 
4./opt/cert/guldresourcewizard.keystore


<!-- Define an HTTP/1.1 Connector on port 8443, JSSE NIO implementation -->
<Connector protocol="org.apache.coyote.http11.Http11NioProtocol"
           sslImplementationName="org.apache.tomcat.util.net.jsse.JSSEImplementation"
           port="8443" .../>

<!-- Define an HTTP/1.1 Connector on port 8443, JSSE NIO2 implementation -->
<Connector protocol="org.apache.coyote.http11.Http11Nio2Protocol"
           sslImplementationName="org.apache.tomcat.util.net.jsse.JSSEImplementation"
           port="8443" .../>

<!-- Define an SSL Coyote HTTP/1.1 Connector on port 8443 -->
<Connector
           protocol="org.apache.coyote.http11.Http11NioProtocol"
           port="8443" maxThreads="200"
           maxParameterCount="1000"
           scheme="https" secure="true" SSLEnabled="true"
           keystoreFile="/opt/cert/guldresourcewizard.keystore"" keystorePass="changeit"
           clientAuth="false" sslProtocol="TLS"/>



<!-- Define an HTTP/1.1 Connector on port 443, JSSE NIO implementation -->
<Connector protocol="org.apache.coyote.http11.Http11NioProtocol"
           sslImplementationName="org.apache.tomcat.util.net.jsse.JSSEImplementation"
           port="443" .../>

<!-- Define an HTTP/1.1 Connector on port 443, JSSE NIO2 implementation -->
<Connector protocol="org.apache.coyote.http11.Http11Nio2Protocol"
           sslImplementationName="org.apache.tomcat.util.net.jsse.JSSEImplementation"
           port="443" .../>

<!-- Define an SSL Coyote HTTP/1.1 Connector on port 443 -->
<Connector
           protocol="org.apache.coyote.http11.Http11NioProtocol"
           port="443" maxThreads="200"
           maxParameterCount="1000"
           scheme="https" secure="true" SSLEnabled="true"
           keystoreFile="/opt/cert/guldresourcewizard.keystore"" keystorePass="changeit"
           clientAuth="false" sslProtocol="TLS"/>



<Connector port="8443" protocol="HTTP/1.1" SSLEnabled="true"
               maxThreads="150" scheme="https" secure="true"
               keystoreFile="/opt/tomcat9/conf/guldresourcewizard.keystore" keystorePass="123456"
               clientAuth="false" sslProtocol="TLS" sslVerifyClient="optional"
               sslEnabledProtocols="TLSv1.2,TLSv1.1,SSLv2Hello"/>

Enter keystore password:  changeit


***
1. sudo systemctl status tomcat9
2. CATALINA_HOME="/usr/share/tomcat"
3. backup war
4. sudo cp /opt/tomcat/webapps/ProductLicense.war /home/wizard/backup/ProductLicense.war
5. deploy
6. sudo cp /home/wizard/ProductLicense.war /opt/tomcat/webapps/ProductLicense.war 
7. stop
8. sudo systemctl stop tomcat9
9. sudo systemctl start tomcat9
10. sudo systemctl status tomcat9

tomcat batman123#



ALTER TABLE `license`.`contact` 

CREATE TRIGGER testref BEFORE INSERT ON test1
  FOR EACH ROW BEGIN
    INSERT INTO test2 SET a2 = NEW.a1;
    DELETE FROM test3 WHERE a3 = NEW.a1;
    UPDATE test4 SET b4 = b4 + 1 WHERE a4 = NEW.a1;
  END;


