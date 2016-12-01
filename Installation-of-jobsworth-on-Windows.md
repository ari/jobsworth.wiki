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
You can start MySQL in standalone mode with below command.
`cd bin`<br/>
`mysqld.exe --defaults-file=../my.ini --standalone`<br/>
# Tomcat
Download Tomcat from [Apache web site](http://tomcat.apache.org/download-90.cgi). You can use 64-bit Windows zip version.<br/>
Extract zip archive in folder.
## Configuration
Edit webapps\manager\WEB-INF\web.xml configuration file. Set max-file-size and max-request-size to 82428800 for uploading war file.
## Installing jobsworth

## First run