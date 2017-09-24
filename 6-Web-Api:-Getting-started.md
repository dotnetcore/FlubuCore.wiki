
## About
With flubu web api you can execute flubu scripts remotely. Mainly it is ment to automate deployment from your build server to test/production enviroment but it can be used for any other flubu script execution.

Web Api supports:

- Executing flubu scripts on the server where web api is deployed.
- Uploading (deploy or any other) packages to the server where web api is deployed.
- Deleting packages from server where web api is deployed.
- Uploading flubu scripts to the server where web api is deployed.
 
## Requirments

- .net core sdk installed on the server

## Getting started
In this getting started tutorial we will:
- Deploy web api to the server.
- Write deployment script that will deploy mvc example application on the sever.
- Write build script that will upload deployment package of the example application to the server and execute deployment script that we wrote.

### Web api deployment
- Get web api deploy package from https://github.com/flubu-core/Releases.
- Copy web api deployment package to the server where you want to execute flubu script.
- Unzip the package.
- Set web api deployment configuration settings in the unzipped DeploymentConfig.json file. More about specific deployment config settings can be found here:  TODO
- On windows server run deploy.bat to deploy the web api
- On linux/mac server run: dotnet restore and after that: dotnet flubu -s=deploymentscript.cs
- On deployed localtion run dotnet FlubuCore.WebApi.dll to selfhost web api. You can ofcourse also host it for example on iis...

#### IIS deployment
 How to deploy asp .net core application see: https://docs.microsoft.com/en-us/aspnet/core/publishing/iis?tabs=aspnetcore2x

Some actions might need administration rights like starting / stoping the application pool. If that's the case u have to change identity on the application pool where you hosted the web api. Go to Application pools -> Web api app pool -> Advanced settings -> process modell -> Identity. And change to user which has admin rights.