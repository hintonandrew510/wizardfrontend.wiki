# Following these steps

* Michael sent email to download new certification

* Download  GoDaddy Tomcat zip contents to server to new server folder name like 2025SSL

* Certificate Signing Request file is part of the Tomcat.zip file for example fff23c14109f461b.crt 
*  **key store passwword = changeit**
* Generate the Tomcat KeyStore
* **keytool -keysize 2048 -genkey -alias tomcat -keyalg RSA -keystore tomcat.keystore2024**
* This step creates the keystore file all right, but more importantly it creates the keypair, of type RSA.
* Generate the Certificate KeyStore
* **keytool -genkey -alias tomcatCert -keyalg RSA -keystore tomcat.keystore2024**

* Merge certs into one file
* **cat fd423c14109f461b.crt gd_bundle-g2-g1.crt > combinedcerts**
* Create P12 keystore
* **keytool -importkeystore -srckeystore tomcat.keystore2024 -destkeystore tomcatkey.p12 -deststoretype PKCS12 -storepass changeit**
* Generate PEM
* **openssl pkcs12 -in tomcatkey.p12 -out tomcatkey.pem -nodes**
* Exporting remaining CRT files to keystore...
* **openssl pkcs12 -export -chain -CAfile gd_bundle-g2-g1.crt -in combinedcerts -inkey tomcatkey.pem -out new.tomcat.keystore -name tomcat -passout pass:changeit**
* ignore this error
* **And in this last step I'm getting the following error: "No certificate matches private key"**
*You can run the following command to list the content of your keystore file (and alias name):
* **keytool -v -list -keystore new.tomcat.keystore


* find apache-tomcat-10.1.44 folder
* **sudo systemctl status tomcat9**
* **cd /opt/apache-tomcat-10.1.44/conf**
* make backup of server.xml
* **cp server.xml server.xml26oct2024**
* make backup of new.tomcat.keystore
* **cp new.tomcat.keystore new.tomcat.keystoreoct2024**
* edit serverl.xml
* **nano server.xml**
* find **Certificate certificateKeystoreFile="conf/new.tomcat.keystore"type="RSA"**

* keytool -import -alias tomcat -file combinedcerts -keypass keypass -keystore keystore2024.jks -storepass changeit
* cp keystore2024.jks /opt/apache-tomcat-10.1.44/conf

* openssl x509 -outform der -in fd423c14109f461b.pem -out fd423c14109f461b.der
* openssl x509 -outform der -in gdig2.crt.pem -out gdig2.crt.der
* keytool -import -alias tomcat -keystore keystore2024.jks -file certificate.der

* cat fd423c14109f461b.crt gd_bundle-g2-g1.crt certificate.der gdig2.crt.der> allcombinedcerts
* keytool -import -alias tomcat -file allcombinedcerts -keypass keypass -keystore keystore2024.jks -storepass changeit


* keytool -import -alias root -keystore new.tomcat.keystore -trustcacerts -file gd_bundle-g2-g1.crt -storepass changeit

* keytool -import -alias tomcat -keystore new.tomcat.keystore -trustcacerts -file fd423c14109f461b.crt -storepass changeit







