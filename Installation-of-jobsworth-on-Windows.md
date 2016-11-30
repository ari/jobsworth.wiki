# Downloading
# MySQL
Download MySQL from [MySQL web site](http://dev.mysql.com/downloads/mysql/). You can use Windows (x86, 64-bit), ZIP Archive for manual start/stop for testing.
Extract zip archive in folder and create new data folder in same folder with bin.
## Sample my.ini file
`[mysqld]`<br/>
`basedir = ../`<br/>
`datadir = ../data`<br/>
`sql_mode=NO_ENGINE_SUBSTITUTION,STRICT_TRANS_TABLES`<br/>
## Initialize MySQL
In command promt go to MySQL folder and run below commands.<br/>
`cd bin`<br/>
`mysqld --defaults-file=../my.ini --initialize-insecure`<br/>
# Tomcat
Download Tomcat from Apache web site<br/>
# First run