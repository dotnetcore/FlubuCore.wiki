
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
- Write deployment script that will deploy example application on the sever.
- Write build script that will upload deployment package of the example application to the server and execute deployment script that we wrote.