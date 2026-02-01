# Procedure to Deploy 2 Tier project(automated)
- Install java
- Install maven
- Install tomcat
- Pull the source code 
## Execute shell file
- Go inside the project
build
```bash
cd fastrack
```
- Execute Shell File
```bash
bash deploy_web.sh
```
```
# Procedure to Deploy 2 Tier project (manually)
#!/bin/bash
###############################################################################
# Manual Deployment Script – 2-Tier Java Application
# Apache Tomcat 9 + Maven + Java 17
# This script automates the SAME steps done manually
###############################################################################

set -e

TOMCAT_VERSION="9.0.115"
TOMCAT_DIR="$HOME/apache-tomcat-$TOMCAT_VERSION"
APP_NAME="fastrack"

echo "🔹 Updating system..."
sudo apt update -y

echo "🔹 Installing Java..."
sudo apt install openjdk-17-jre-headless -y

echo "🔹 Downloading Apache Tomcat..."
wget https://dlcdn.apache.org/tomcat/tomcat-9/v$TOMCAT_VERSION/bin/apache-tomcat-$TOMCAT_VERSION.tar.gz

echo "🔹 Extracting Tomcat..."
tar -zxvf apache-tomcat-$TOMCAT_VERSION.tar.gz
rm -rf apache-tomcat-$TOMCAT_VERSION.tar.gz

echo "🔹 Configuring Tomcat users..."
cat <<EOF >> $TOMCAT_DIR/conf/tomcat-users.xml
<role rolename="manager-gui"/>
<role rolename="manager-script"/>
<role rolename="manager-jmx"/>
<role rolename="manager-status"/>
<user username="admin" password="admin"
      roles="manager-gui,manager-script,manager-jmx,manager-status"/>
EOF

echo "🔹 Allowing remote access to Tomcat manager..."
sed -i 's/<Valve className="org.apache.catalina.valves.RemoteCIDRValve"/<!-- <Valve className="org.apache.catalina.valves.RemoteCIDRValve"/' \
$TOMCAT_DIR/webapps/manager/META-INF/context.xml

echo "🔹 Starting Tomcat..."
sh $TOMCAT_DIR/bin/startup.sh

echo "🔹 Cloning application repository..."
git clone https://github.com/sakit333/fastrack.git

echo "🔹 Installing Maven..."
sudo apt install maven -y

echo "🔹 Building application..."
cd fastrack
mvn clean package
cd ~

echo "🔹 Deploying WAR file..."
cp fastrack/target/fastrack.war $TOMCAT_DIR/webapps/

echo "🔹 Restarting Tomcat..."
sh $TOMCAT_DIR/bin/shutdown.sh
sleep 5
sh $TOMCAT_DIR/bin/startup.sh

echo "✅ Manual deployment completed successfully!"
echo "🌐 Access the app at: http://<SERVER-IP>:8080/$APP_NAME"

