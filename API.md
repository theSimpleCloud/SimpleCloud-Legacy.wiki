SimpleCloud provides an API that you can use from everywhere. To use the API add the following to your pom.xml file.

`<repository>
    <id>gradle-release-local</id>
    <url>https://repo.thesimplecloud.eu/artifactory/list/gradle-release-local/</url>
</repository>
<dependency>
     <groupId>eu.thesimplecloud.simplecloud</groupId>
     <artifactId>simplecloud-api</artifactId>
     <version>1.1.6-BETA</version>
     <scope>provided</scope>
</dependency>
<dependency>
     <groupId>eu.thesimplecloud.simplecloud</groupId>
     <artifactId>simplecloud-plugin</artifactId>
     <version>1.1.6-BETA</version>
     <scope>provided</scope>
</dependency>
<dependency>
     <groupId>eu.thesimplecloud.simplecloud</groupId>
     <artifactId>simplecloud-plugin</artifactId>
     <version>1.1.6-BETA</version>
     <scope>provided</scope>
</dependency>
<dependency>
     <groupId>eu.thesimplecloud.simplecloud</groupId>
     <artifactId>simplecloud-base</artifactId>
     <version>1.1.6-BETA</version>
     <scope>provided</scope>
</dependency>
<dependency>
     <groupId>eu.thesimplecloud.simplecloud</groupId>
     <artifactId>simplecloud-launcher</artifactId>
     <version>1.1.6-BETA</version>
     <scope>provided</scope>
</dependency>`

# CloudAPI
The CloudAPI class is accessible from everywhere in the network. It is used to get information about Services, Groups, Wrappers, Players, Templates and call events send messages.
### Services
Services in SimpleCloud are all proxies and servers.
To get all services use:

`CloudAPI.getInstance().getCloudServiceManager().getAllCachedObjects();`

To get a specific service use:

`CloudAPI.getInstance().getCloudServiceManager().getCloudServiceByName("Lobby-1");`

### Groups
Services in SimpleCloud are all proxies and servers.
To get all groups use:

`CloudAPI.getInstance().getCloudServiceGroupManager().getAllCachedObjects();`

To get a specific group use:

`CloudAPI.getInstance().getCloudServiceGroupManager().getServiceGroupByName("Lobby-1");`

### Start a service
To start a service you need the group of the service you want to start first.




