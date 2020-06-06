# Download
Download the cloud and execute the start file. The cloud will now install all required dependencies.
# Setup
After all dependencies are installed the setup begins.
### 1. Question: Language
In the first question, you can choose a language. At the moment only English is supported.
### 2. Question: Ip
In this question, you can choose whether you like your IP automatically fetched, so you don't have to type it. If you want to start a wrapper choose no.
Type no if you want to test the cloud on your local computer. Otherwise, the cloud will fail to bind the server.
If you choose no you have to enter the IP manually in the next question. The IP must be the IP of the manager.
Manager -> Enter the ip of your server
Wrapper -> Enter the ip of your manager's server
### 3. Question: Manager or Wrapper
In this question, you simply choose whether you want to start the manager or the wrapper.
## MongoDB setup
In this setup, you have to provide the connection information to your MongoDB database.
### Congratulations, the cloud is now set up.
## Create a group
To create a group use the "create" command. The you can choose from three group types.
If you want to create a proxy group use:

`create proxygroup`

If you want to create a lobby group use:

`create lobbygroup`

If you want to create a simple server group use:

`create servergroup`

Now you have to follow the instructions.

### Note: If you create a proxygroup you have to specify a wrapper. If you have installed the InternalWrapper-Module you must type "InternalWrapper" there.

