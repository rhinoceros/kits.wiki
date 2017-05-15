```

#!/bin/bash

gen_settings_xml()
{
cat >settings.xml <<"EOF"
<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0" 
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">
 
  <pluginGroups>
  </pluginGroups>

  <proxies>
  </proxies>
   <servers>

               <server>
                        <id>releases</id>
                        <username>DEPLOYMENT_USER</username>
                        <password>DEPLOYMENT_USER_PASSWORD</password>

              </server>

              <server>
                        <id>thirdparty</id>
                        <username>DEPLOYMENT_USER</username>
                        <password>DEPLOYMENT_USER_PASSWORD</password>
              </server>
  </servers>

  <mirrors>
 	<mirror>
      <id>Nexus</id>
      <name>Nexus_Central</name>
      <url>http://172.18.8.66:8081/nexus/content/groups/public</url>
      <mirrorOf>central</mirrorOf>
    </mirror>
  </mirrors>
  <profiles>
	<profile> 
		<id>chanjet-profile</id> 
		<activation> 
			<activeByDefault>true</activeByDefault> 
		</activation> 
		<properties>
			<releases.deploy.url>http://172.18.8.66:8081/nexus/content/repositories/releases/</releases.deploy.url>
                </properties>
			
		<repositories> 
			<repository> 
				<id>public-repository</id> 
				<url>http://172.18.8.66:8081/nexus/content/groups/public</url> 
				<snapshots>
					<enabled>true</enabled> 
				</snapshots> 
				<releases> 
					<enabled>true</enabled> 
					<updatePolicy>never</updatePolicy>
				</releases>
			</repository>
			<repository> 
				<id>snapshots-repository</id> 
				<url>http://172.18.8.66:8081/nexus/content/repositories/snapshots</url> 
				<snapshots>
					<enabled>true</enabled> 
				</snapshots> 
				<releases> 
					<enabled>true</enabled> 
					<updatePolicy>never</updatePolicy>
				</releases>
			</repository>
		</repositories> 
		<pluginRepositories>
			<pluginRepository>
				<id>public-pluginRepository</id>
				<url>http://172.18.8.66:8081/nexus/content/groups/public</url>
				<snapshots>
					<enabled>true</enabled> 
				</snapshots> 
				<releases> 
					<enabled>true</enabled> 
					<updatePolicy>never</updatePolicy>
				</releases>
			</pluginRepository>
		</pluginRepositories>
	</profile>

  </profiles>

</settings>

EOF





source /etc/profile
export MAVEN_OPTS="-Xmx2000m -XX:MaxPermSize=128m"
set -e

f_gen()
{
mvn archetype:generate -DgroupId=com.company.mvn \
                       -DartifactId=demo \
                       -Dversion=1.0 \
                       -DarchetypeArtifactId=maven-archetype-quickstart \
                       -DinteractiveMode=false
}
[ -e demo ] || f_gen
cd demo
mvn clean install deploy -Dmaven.test.skip=true \
-DaltDeploymentRepository=releases::default::http://172.18.8.66:8081/nexus/content/repositories/releases/ \
-s ../settings.xml

#-DaltReleaseDeploymentRepository=releases::default::http://maven.rd.chanjet.com/nexus/content/repositories/releases/


```
