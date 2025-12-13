# Following these steps

* Michael sent email to download new certification

* Download  GoDaddy Tomcat zip contents to server to new server folder name like 2025SSL

* create new directory like /home/wizard/2026ssl
* download files from go daddy to /home/wizard/2026ssl
* backup keystroke
* cp /opt/apache-tomcat-10.1.44/conf/new.tomcat.keystore oldback.keystore 
* copy existing keystone to /home/wizard/2026ssl 
* cd /home/wizard/2026ssl
* cp /opt/apache-tomcat-10.1.44/conf/new.tomcat.keystore .
* Import the Root and Intermediate Certificates
* keytool -import -trustcacerts -alias gd_bundleX -file gd_bundle-g2-g1.crt -keystore new.tomcat.keystore
* Import your Primary Domain Certificate
* Replace your_alias_name with the exact alias used when you first generated the CSR.
* Replace yourdomain.crt with the actual filename of your primary certificate file.
* Import the main certificate file issued for your domain using the same alias as the original private key entry in your keystore (often * "tomcat", "server", or your domain name). This replaces the old certificate associated with your private key.
* keytool -import -trustcacerts -alias tomcat -file 29XXXn.crt -keystore new.tomcat.keystore
* Verify the Installation
* keytool -list -v -keystore new.tomcat.keystore
* copy new keystone
* cp new.tomcat.keystore /opt/apache-tomcat-10.1.44/conf/.
* Restart your Server
* **sudo systemctl status tomcat10**
* **sudo systemctl stop tomcat10**
* **sudo systemctl start tomcat10**









