# MySQL
Download MySQL from [MySQL web site](http://dev.mysql.com/downloads/mysql/). You can use Windows (x86, 64-bit), ZIP Archive for manual start/stop for testing.
Extract zip archive in folder and create new data folder in same folder with bin.
## Sample my.ini file
`[mysqld]`<br/>
`basedir = ../`<br/>
`datadir = ../data`<br/>
`sql_mode=NO_ENGINE_SUBSTITUTION,STRICT_TRANS_TABLES`<br/>
`character-set-server = utf8`<br/>
`collation-server = utf8_unicode_ci`<br/>
`skip-character-set-client-handshake`<br/>
## Initialize MySQL
In command promt go to MySQL folder and run below commands.<br/>
`cd bin`<br/>
`mysqld --defaults-file=../my.ini --initialize-insecure`<br/>
## Start MySQL
You can start MySQL in standalone mode with below command.<br/>
`cd bin`<br/>
`mysqld.exe --defaults-file=../my.ini --standalone`<br/>
# Tomcat
Download Tomcat from [Apache web site](http://tomcat.apache.org/download-90.cgi). You can use 64-bit Windows zip version.<br/>
Extract zip archive in folder.
## Configuration
Edit conf\tomcat-users.xml configuration file. Add below line to tomcat-users element:<br/>
`<role rolename="manager-gui"/>`<br/>
`<role rolename="admin-gui"/>`<br/>
`<user username="tomcat" password="s3cret" roles="manager-gui,admin-gui"/>`<br/>
Edit webapps\manager\WEB-INF\web.xml configuration file. Set max-file-size and max-request-size to 82428800 for uploading war file.
## Installing jobsworth
Start Tomcat from command line using startup.bat file in bin folder.<br/>
Open your browser and go to [http://localhost:8080/manager/](http://localhost:8080/manager/)<br/>
Type user name and pass (admin/s3cret) for login.<br/>
Browse jobsworth's ROOT.war file from WAR file to deploy section and deploy.
### jobsworth configuration
Edit conf\context.xml and remove existing configuration in Context element and add jobsworth configuration given in sample.<br/>
Change db settings.<br/>
storeroot and cache_path path must be setted. Also folders must be created.<br/>
### Creating jobsworth database
Go to MySQL bin folder and use below command for opening MySQL command line tool.<br/>
`mysql.exe -u root`<br/>
Type below command for create database.<br/>
`CREATE DATABASE jobsworth CHARACTER SET utf8 COLLATE utf8_unicode_ci;`<br/>
## First run
Shutdown Tomcat with using shutdown.bat file and start with again start.bat.<br/>
Open jobsworth in your browser [http://localhost:8080/](http://localhost:8080/)<br/>
Use "admin" as username and use "password" for password.