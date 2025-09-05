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
Google server user 21243086  password Wizardfix2024!$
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
* tail -n 100 /opt/apache-tomcat-10.1.44/logs/catalina.out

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
SSL port 443 create keystore
https://www.haproxy.org/




Enter keystore password:  changeit
https://stackoverflow.com/questions/44468553/godaddy-ssl-certificate-installation-in-tomcat-no-certificate-matches-private

1. keytool -keysize 2048 -genkey -alias tomcat -keyalg RSA -keystore tomcat.keystore
2. keytool -genkey -alias tomcatCert -keyalg RSA -keystore tomcat.keystore
3. keytool -certreq -alias tomcat -file csr.txt -keystore tomcat.keystore -storepass pa$$word
4. cat mydomain.crt gd_bundle-g2-g1.crt > combinedcerts
5. keytool -importkeystore -srckeystore tomcat.keystore -destkeystore tomcatkey.p12 -deststoretype PKCS12 -storepass pa$$word
6. openssl pkcs12 -in tomcatkey.p12 -out tomcatkey.pem -nodes
7, openssl pkcs12 -export -chain -CAfile gd_bundle-g2-g1.crt -in combinedcerts -inkey tomcatkey.pem -out new.tomcat.keystore -name tomcat -passout pass:pa$$word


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


