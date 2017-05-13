### .net core Tasks

|                                               |                                                                                                                                                 |
|-----------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| [ExecuteDotnetTask]                           | Executes specified dotnet command.                                                                                                              |
| [DotnetRestoreTask][ExecuteDotnetTask]        | Restores the dependencies and tools for a given application / project..                                                                         |
| [DotnetPublishTask][ExecuteDotnetTask]        | compiles the application, reads through its dependencies specified in the project file and publishes the resulting set of files to a directory. |
| [DotnetBuildTask][ExecuteDotnetTask]          | Builds a project and all of its dependencies.                                                                                                   |
| [DotnetPackTask][ExecuteDotnetTask]           | command builds the project and creates NuGet packages. The result of this command is a NuGet package.                                           |
| [DotnetTestTask][ExecuteDotnetTask]           | Runs tests using a test runner specified in the project.json / csproj.                                                                          |
| [DotnetCleanTask][ExecuteDotnetTask]          | Cleans the output of a project.                                                                                                                 |
| [UpdateNetCoreVersionTask][ExecuteDotnetTask] | Updates the version in csproj / project.json file                                                                                               |

check flubu source code for other tasks.

  [ExecuteDotnetTask]: https://bitbucket.org/zoroz/flubu.core/wiki/4%20Tasks