# Following these steps

* Michael sent email to download new certification

* Download  GoDaddy Tomcat zip contents to server to new server folder name like 2025SSL

* Certificate Signing Request file is part of the Tomcat.zip file for example fff23c14109f461b.crt 
* Generate the Tomcat KeyStore
* **keytool -keysize 2048 -genkey -alias tomcat -keyalg RSA -keystore tomcat.keystore(YYYY)**
* This step creates the keystore file all right, but more importantly it creates the keypair, of type RSA.
* Generate the Certificate KeyStore
* **keytool -genkey -alias tomcatCert -keyalg RSA -keystore tomcat.keystore(YYYY)**

* Merge certs into one file
* **cat mydomain.crt gd_bundle-g2-g1.crt > combinedcerts**
* Create P12 keystore
* **keytool -importkeystore -srckeystore tomcat.keystore(yyyy) -destkeystore tomcatkey.p12 -deststoretype PKCS12 -storepass changeit**
* Exporting remaining CRT files to keystore...

keytool -genkey -alias tomcatCert -keyalg RSA -keystore tomcat.keystore
keytool -certreq -alias tomcat -file csr.txt -keystore tomcat.keystore -storepass pa$$word
cat mydomain.crt gd_bundle-g2-g1.crt > combinedcerts
keytool -importkeystore -srckeystore tomcat.keystore -destkeystore tomcatkey.p12 -deststoretype PKCS12 -storepass pa$$word
openssl pkcs12 -in tomcatkey.p12 -out tomcatkey.pem -nodes 7, openssl pkcs12 -export -chain -CAfile gd_bundle-g2-g1.crt -in combinedcerts -inkey tomcatkey.pem -out new.tomcat.keystore -name tomcat -passout pass:pa$$word




