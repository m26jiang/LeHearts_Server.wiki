<p>
Instructions for running local server.

A. Install Java 7/8

sudo apt-get install default-jre
sudo apt-get install default-jdk

GET PATH:
sudo update-alternatives --config java
-> “/usr/lib/jvm/java-7-openjdk-amd64/jre/bin/java
”

sudo vim /etc/environment
JAVA_HOME="YOUR_PATH"

source /etc/environment
echo $JAVA_HOME

B. Install Eclipse (standard for java EE developers)

download and unzip, run

C. Pull Repo from https://github.com/m26jiang/LeHearts_Server.git

D. Add repo to eclipse + install tomcat apache

Add new “Dynamic Web Project”

When prompted, select Apache Tomcat V7.0 server, and select a directory for installation.

Eclipse will do the download and installation. Make sure the JRE is selected correctly. 

For project name, type: LeHearts_Server

Copy the REPO directory into the WORKSPACE

E. Setup Server

Go to the Servers tab near the bottom (or use new -> other -> server)

Add Tomcat Apache 7.0 Server and Add resources LeHearts_Server

Start the Server!

F. If there is an error with Index.jsp, DELETE it and RE-RUN 
<p>