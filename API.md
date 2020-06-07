SimpleCloud provides an API that you can use from everywhere. To use the API add the following to your pom.xml file.

	<repository>
		<id>gradle-release-local</id>
		<url>https://repo.thesimplecloud.eu/artifactory/list/gradle-release-local/</url>
	</repository>
        <!--For plugins and modules-->
	<dependency>
		 <groupId>eu.thesimplecloud.simplecloud</groupId>
		 <artifactId>simplecloud-api</artifactId>
		 <version>1.1.6-BETA</version>
		 <scope>provided</scope>
	</dependency>
        <!--For plugins only-->
	<dependency>
		 <groupId>eu.thesimplecloud.simplecloud</groupId>
		 <artifactId>simplecloud-plugin</artifactId>
		 <version>1.1.6-BETA</version>
		 <scope>provided</scope>
	</dependency>
        <!--For modules only-->
	<dependency>
		 <groupId>eu.thesimplecloud.simplecloud</groupId>
		 <artifactId>simplecloud-base</artifactId>
		 <version>1.1.6-BETA</version>
		 <scope>provided</scope>
	</dependency>
        <!--For modules only-->
	<dependency>
		 <groupId>eu.thesimplecloud.simplecloud</groupId>
		 <artifactId>simplecloud-launcher</artifactId>
		 <version>1.1.6-BETA</version>
		 <scope>provided</scope>
	</dependency>

# CloudAPI
The CloudAPI class is accessible from everywhere in the network. It is used to get information about Services, Groups, Wrappers, Players, Templates and call events send messages.
## Services
Services in SimpleCloud are all proxies and servers.
To get all services use:

    CloudAPI.getInstance().getCloudServiceManager().getAllCachedObjects();

To get a specific service use:

    CloudAPI.getInstance().getCloudServiceManager().getCloudServiceByName("Lobby-1");

## Groups
Services in SimpleCloud are all proxies and servers.
To get all groups use:

    CloudAPI.getInstance().getCloudServiceGroupManager().getAllCachedObjects();

To get a specific group use:

    CloudAPI.getInstance().getCloudServiceGroupManager().getServiceGroupByName("Lobby-1");

### Start a service
To start a service you need the group of the service you want to start first.


    ICloudServiceGroup serviceGroup = CloudAPI.getInstance().getCloudServiceGroupManager().getServiceGroupByName("Lobby");
    serviceGroup.startNewService();

To start a service with custom settings use:

    ITemplate template = CloudAPI.getInstance().getTemplateManager().getTemplateByName("Lobby");
    ICloudServiceGroup serviceGroup = CloudAPI.getInstance().getCloudServiceGroupManager().getServiceGroupByName("Lobby");
    serviceGroup.createStartConfiguration() //Creates a new start configuration to apply custom settings
        .setMaxMemory(1024) //Sets the amount of memory in MB
        .setMaxPlayers(10) //Sets the maximum amount of players
        .setTemplate(template) //Sets the template to use
        .setServiceNumber(1) //Sets the service number e.g. Lobby-1 1 would be the service number
        .startService(); //Starts the service

You don't need to call any of these methods. The settings of the group will be set as default.

    ICloudServiceGroup serviceGroup = CloudAPI.getInstance().getCloudServiceGroupManager().getServiceGroupByName("Lobby");
    serviceGroup.createStartConfiguration() //Creates a new start configuration to apply custom settings
        .setMaxMemory(1024) //Sets the amount of memory in MB
        .startService(); //Starts the service

This is ok too. The cloud will use the template and max-players of the group. The service number will be generated automatically. Only the memory will be overridden.

## CloudPlayer
There are two ways to get a `CloudPlayer`.
The first one is used if you're wiriting a module ore the player is currently connected to the server the plugin is running on.

         ICloudPlayer player = CloudAPI.getInstance().getCloudPlayerManager().getCachedCloudPlayer("Fllip");

This method returns the CloudPlayer from the cache.
The second one is used if the player is not connected to the server your plugin is running on.

        ICommunicationPromise<ICloudPlayer> promise = CloudAPI.getInstance().getCloudPlayerManager().getCloudPlayer("Fllip");

This method sends a request to the manager and returns the `CloudPlayer` if he is online.

## CommunicationPromise
Often when you call an API method you get an `ICommunicationPromise` back. This is done when the cloud cannot deliver the result immediately. Here are ways to deal with the promise.

        ICloudService service = CloudAPI.getInstance().getCloudServiceManager().getCloudServiceByName("BW-1");
        ICommunicationPromise<ICloudPlayer> promise = CloudAPI.getInstance().getCloudPlayerManager().getCloudPlayer("Fllip");
        promise.then(player -> player.connect(service));

The `then` method is called with the result and only if the request was successful. So if the player is not online `then` is never called. To catch the failure or print it use:

        promise.then(player -> player.connect(service)).throwFailure();

This method will just throw the failure. It is sometimes useful if you just want to see if an error occurs but it doesn't catch the error.

        promise.addListener(resultPromise -> {
            if (resultPromise.isSuccess()) {
                ICloudPlayer cloudPlayer = promise.get();
                cloudPlayer.connect(service);
            } else {
                //handle failure
                Throwable cause = resultPromise.cause(); //the cause of the failure.
            }
        });

Please note that `then` and all listeners added to the promise are called in a different thread.

There are also blocking methods to get the result:

        ICloudPlayer player = promise.getBlocking();

This method waits for the promise to complete and returns the result if the request was successful. If it wasn't the cause will be thrown.

        ICloudPlayer player = promise.getBlockingOrNull();

This method waits for the promise to complete and returns the result if the request was successful. If it wasn't this methods returns `null`.