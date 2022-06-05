# DATABASE SETUP

The database used is mariadb. Therefore the connection Drivers are different and they need to be downloaded. And added to the project in eclipse.
For the rest the database has to be initialized with the following:
```
CREATE TABLE user (
	name varchar(50)  NOT NULL,
	surname varchar(50) NOT NULL,
	email varchar(50) NOT NULL,
	password varchar(120) NOT NULL,
	public_key varchar(620) NOT NULL,
	CONSTRAINT user_PK PRIMARY KEY (email)
);
```
```
CREATE TABLE mail (
	sender varchar(50) NOT NULL,
	receiver varchar(50) NOT NULL,
	subject varchar(100) NULL,
	body text NOT NULL,
	signature varchar (120),
	t DATETIME NOT NULL,
	CONSTRAINT mail_FK FOREIGN KEY (sender) REFERENCES user(email),
	CONSTRAINT mail_FK_1 FOREIGN KEY (receiver) REFERENCES user(email)
);
```

```
CREATE TABLE tokens (
	token varchar(20) NOT NULL,
	email varchar(50) NOT NULL,
	CONSTRAINT mail_token_FK FOREIGN KEY (email) REFERENCES user(email),
	CONSTRAINT token_PK PRIMARY KEY (email,token)
);
```
The following are the settings for the DATABASE connection

The user is root, and the password is just an arbitrary, not considered SECURE. It was just for testing purpose.
Also the fact that the user shouldn't be the root is also know, but for the same reason.

```
private static final String USER = "root";
private static final String PWD = "MyN3wP4ssw0rd";
private static final String DRIVER_CLASS = "org.mariadb.jdbc.Driver";
private static final String DB_URL = "jdbc:mariadb://localhost:3306/examDB?encrypt=true;trustServerCertificate=true;";
```

# ENVIRONMENT SETUP

For the environment setup the following are the instructions to follow:


1) Install Java JDK 11 (that's the one used by me)
2) Install Eclipse latest version (currently 2021-12)
3.1) Go to Help -> Install new software... -> Work with: "Latest Eclipse Simultaneous Release - https://download.eclipse.org/releases/latest"
3.2) In the tab below, expand the "Web, XML, Java EE and OSGi Enterprise Development" checkbox
3.3) Check the following elements:
	- Eclipse Java EE Developer Tools
	- Eclipse Java Web Developer Tools
	- Eclipse Java Web Developer Tools - JavaScript Support
	- Eclipse Web Developer Tools
	- Eclipse Web JavaScript Developer Tools
	- JST Server Adapters
	- JST Server Adapters Extension (Apache Tomcat)
3.4) Click Next two times, then accept the licence and click Finish
4) Restart Eclipse
5) Go to Window -> Preferences -> Server -> Runtime Environments -> Add... -> Apache -> Apache Tomcat v10.0 -> Thick 'Create new a local server' -> Next
6) Click 'Download and install...', that should install the latest stable version (currently 10.0.13) -> Choose your favourite folder for Tomcat installation
7) Since now you can see your installed web servers in the Eclipse 'Server' tab, if it is not displayed by default, you can enable it by going to Window -> Show view -> Server

--- Project setup ---

IF YOU WANT TO CREATE A NEW PROJECT
1) Go to File -> New -> Project... -> Web -> Dynamic Web Application
2) Name your project as you want (e.g. ExamProject) -> click Next two times -> Thick 'Generate web.xml deployment descriptor' -> click Finish
3) Right click on the newly created project -> Build path -> Configure build path...
4) Go to Libraries -> Click on classpath -> Add External Jars... -> Add the file "servlet-api.jar" from lib directory inside the Apache Tomcat folder
5) Download the driver of MariaDB https://mariadb.org/download/?t=connector&p=connector-java&r=2.7.3&os=source&pkg=java-source-jar&m=archive and add it to the web app libraries in the eclipse project as well as to the PATH as done previously at point 4.

--- You're ready now to build your Web Application using Java and Tomcat! ---

By using Eclipse you can...
1) create Servlets: right click on project -> New -> Servlet
	(note that Eclipse auto-generated servlets import the old 'javax' package still, replace it with 'jakarta' to work properly)
2) create HTTP/JSP/CSS/JavaScript files: right click on project -> New -> HTTP/JSP/CSS/JavaScript file
3) run your web application: right click on project -> Run As -> Run on Server -> Select the Apache Tomcat server -> Run -> Go to your browser on URL "http://localhost:8080/ExamProject/"
