## Backend Setup

### Prerequisites

1. JDK  11
1. Maven 3+
1. Git
1. Jetty server 9(https://www.eclipse.org/jetty/)


### Installation Steps

Note: Rather than following step 1 and 2 you can directly download war from `https://jenkins.jans.io/maven/io/jans/jans-config-api-server/1.0.0-SNAPSHOT/jans-config-api-server-1.0.0-SNAPSHOT.war` and rename it to `jans-config-api.war`.

1. Clone `Jans Config Api` using the below command.

```
git clone https://github.com/JanssenProject/jans-config-api.git
```

2. Change the directory to the cloned `Jans Config Api` project. 
Edit `jans-config-api\server\src\main\resources\log4j2.xml` to set path of generated log files.
Built the project by skipping the test cases.
```
cd jans-config-api
mvn clean install -Dmaven.test.skip=true
```

3. Download [jetty server 9](https://www.eclipse.org/jetty/). 

4. Now copy `jans-config-api\server\target\jans-config-api.war` to webapps directory of jetty server (`$JETTY_HOME/webapps`). 

5. Create `$JETTY_HOME/custom/libs` and `$JETTY_HOME/custom/config` directories.

6. Copy admin-ui plugin jar from `jans-config-api\plugins\admin-ui-plugin\target\admin-ui-plugin-distribution.jar` to `$JETTY_HOME/custom/libs`.
Note: admin-ui-plugin-distribution.jar can be downloaded from `https://jenkins.jans.io/maven/io/jans/jans-config-api/plugins/admin-ui-plugin/1.0.0-SNAPSHOT/admin-ui-plugin-1.0.0-SNAPSHOT-distribution.jar` (and rename to admin-ui-plugin-distribution.jar).
7. Create `$JETTY_HOME/custom/config/auiConfiguration.properties` with following contents.

```
authserver.clientId=2000.973d9216-4138-4a76-b082-faf428ee7c85
authserver.clientSecret=L97WwQQJKya8
authserver.authzBaseUrl=https://admin-ui-test.gluu.org/jans-auth/restv1/authorize
authserver.scope=openid+profile+email+user_name
authserver.acrValues=basic
authserver.redirectUrl=http://localhost:4100
authserver.frontChannelLogoutUrl=http://localhost:4100/logout
authserver.postLogoutRedirectUri=http://localhost:4100
authserver.tokenEndpoint=https://admin-ui-test.gluu.org/jans-auth/restv1/token
authserver.introspectionEndpoint=https://admin-ui-test.gluu.org/jans-auth/restv1/introspection
authserver.userInfoEndpoint=https://admin-ui-test.gluu.org/jans-auth/restv1/userinfo
authserver.endSessionEndpoint=https://admin-ui-test.gluu.org/jans-auth/restv1/end_session

tokenServer.clientId=2000.973d9216-4138-4a76-b082-faf428ee7c85
tokenServer.clientSecret=L97WwQQJKya8
tokenServer.authzBaseUrl=https://admin-ui-test.gluu.org/jans-auth/restv1/authorize
tokenServer.scope=openid+profile+email+user_name
tokenServer.acrValues=basic
tokenServer.redirectUrl=https://admin-ui-test.gluu.org/admin
tokenServer.logoutUrl=https://admin-ui-test.gluu.org/admin
tokenServer.tokenEndpoint=https://admin-ui-test.gluu.org/jans-auth/restv1/token
tokenServer.introspectionEndpoint=https://admin-ui-test.gluu.org/jans-auth/restv1/introspection
tokenServer.userInfoEndpoint=https://admin-ui-test.gluu.org/jans-auth/restv1/userinfo


## licenseSpring details

licenseSpring.apiKey=xxxx-xxxxx-xxxx-xxxxx-xxxx
licenseSpring.productCode=xxxxxxxx
licenseSpring.sharedKey=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
licenseSpring.managementKey=xxxxxxxx.xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
licenseSpring.enabled=false
```

8. Create `$JETTY_HOME/webapps/jans-config-api.xml`. Set absolute path of `admin-ui-plugin-distribution.jar` in `extraClasspath` tag.

```
<?xml version="1.0"  encoding="ISO-8859-1"?>
<!DOCTYPE Configure PUBLIC "-//Jetty//Configure//EN" "http://www.eclipse.org/jetty/configure_9_0.dtd">

<Configure class="org.eclipse.jetty.webapp.WebAppContext">
      <Set name="contextPath">/jans-config-api</Set>
      <Set name="war">
              <Property name="jetty.webapps" default="." />/jans-config-api.war
      </Set>
      <Set name="extractWAR">true</Set>

      <Set name="extraClasspath"><path_to_jetty_home_folder>/custom/libs/admin-ui-plugin-distribution.jar</Set>

</Configure>
```

9. Download `/etc/jans/conf/jans.properties`, `/etc/jans/conf/jans-ldap.properties`, `/etc/jans/conf/salt` and `/etc/certs/opendj.pkcs12` from `admin-ui-test.gluu.org` server to `$JETTY_HOME/custom/config/conf` folder locally. Set `ssl.trustStoreFile=<path_to_jetty_home_folder>/custom/config/conf/opendj.pkcs12` value of `$JETTY_HOME/custom/config/conf/jans-ldap.properties`.

10. Tunnel `admin-ui-test.gluu.org` database. 
```
ssh -L 1636:localhost:1636 -C -N -l root admin-ui-test.gluu.org -p 22222
```

11. Change directory to `$JETTY_HOME` folder and start the jetty server using the below command. Check `http://localhost:8080/jans-config-api/admin-ui/oauth2/config`.
```
java -jar start.jar -Djans.base=<path_to_jetty_home_folder>/custom/config
```

## Frontend Setup

### Prerequisites

1. Node (14.x)
```
curl -sL https://deb.nodesource.com/setup_14.x | sudo bash -
sudo apt -y install nodejs
```
### Installation Steps

1. Clone the `Gluu flex` project using the below command. 

```
https://github.com/GluuFederation/flex
```

2. Change the directory to the `admin-ui` directory of cloned `flex` project and execute the below commands.

```
cd admin-ui
rm -rf jans_config_api
npm install @openapitools/openapi-generator-cli -g
npm run api
npm install

npm run start
```

3. Once the project is compiled and started, UI can be accessed at URL: `http://localhost:4100`

4. Use the below credentials to login to UI.

username: admin

password: Gluu1234.