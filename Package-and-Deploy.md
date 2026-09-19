1. Open terminal to scr . 
2. mvn clean install -DskipTests
3. upload war to server
4. ftp://wizard@97.74.232.85 Superman123#
#4. ftp://97.74.232.85 wizard Superman123#
1.     cd /Users/andrewhinton/Documents/GitHub/wizardfrontendToday/mavenprojectSCR/target
1.     sftp wizard@97.74.232.85
1.     cd deploy
1.     put scr.war
1.     sudo cp /home/wizard/deploy/scr.war /opt/apache-tomcat-10.1.44/webapps/scr.war
1.     ssh wizard@97.74.232.85 Superman123#
5. ssh wizard@97.74.232.85  Superman123#
6. sudo cp /home/wizard/deploy/scr.war /opt/apache-tomcat-10.1.44/webapps/scr.war
6. Deploy sudo cp /home/wizard/scrs.war /opt/tomcat/webapps/scr.war


***
cp /opt/apache-tomcat-10.1.44/webapps/scr.war /home/wizard/backup/.
sudo cp /home/wizard/deploy/scr.war /opt/apache-tomcat-10.1.44/webapps/scr.war




***

wizard:Superman123#@97.74.232.85

***
compile
1. sudo javac -cp "/home/aah/WEB-INF/lib/*:/home/aah/WEB-INF/classes" GoogleVerificationController.java 
1. sudo javac -cp "/home/aah/WEB-INF/lib/*:/home/aah/WEB-INF/classes" GoogleSlideController.java
1. sudo cp *.class  /home/aah/WEB-INF/classes/web/google/slide
1. sudo cp GoogleVerificationController.class  /home/aah/WEB-INF/classes/web/google/slide
***
war
1. cd /to/your/folder/location
2. sudo jar -cvf scr.war *
3. sudo cp scr.war /opt/apache-tomcat-10.1.44/webapps/
***
Command to unzip/explode the war file
1. cd deploy folder
2. delete all contain sudo rm *.*
3. sudo cp  /opt/apache-tomcat-9.0.80/webapps/scr.war .
3.1 sudo cp  /opt/apache-tomcat-9.0.80/webapps/ProductLicense.war ProductLicense.warbak
3.2 sudo cp  ProductLicense.war  /opt/apache-tomcat-9.0.80/webapps/.
4. sudo jar -xvf scr.war 