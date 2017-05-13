Tasks
=====

See code documentation for detailed task documentation. Some tasks might be missing in documentation. See flubu fluent interface for full list of tasks.

### Tasks

| Task name                                        | description                                                                          |
|--------------------------------------------------|--------------------------------------------------------------------------------------|
| [RunProgramTask]                                 | Task runs specified external program                                                 |
| [CompileSolutionTask][RunProgramTask]            | Task compiles specified solution.                                                    |
| [PackageTask]                                    | Task Packages specified directories and files into specified directory or zip file.. |
| [GenerateCommonAssemlbyInfoTask][RunProgramTask] | Task generates common assembly info for solution                                     |
| [NUnitTask][RunProgramTask]                      | Task runs nunit tests                                                                |
| [NUnitWithDotCoverTask][RunProgramTask]          | Task runs nunit tests in combination with dotCover test coverage analysis            |
| [PublishNugetPackageTask][RunProgramTask]        | Task publishes nuget package to specified nuget server                               |
| [UpdateXmlFileTask][RunProgramTask]              | Updates an XML file using the specified update commands.                             |
| [UpdateJsonFileTask][RunProgramTask]             | Task updates an JSON file using the specified update commands.                       |
| [CleanoutputTask][RunProgramTask]                | Task clean all projects outputs in solution.                                         |
| [CreateAppPoolTask][RunProgramTask]              | Task creates new application pool in iis.                                            |
| [ControlAppPoolTask][RunProgramTask]             | Task can start/stop application pool.                                                |
| [DeleteAppPoolTask][RunProgramTask]              | Task deletes specified application pool.                                             |
| [CreateWebApplicationTask][RunProgramTask]       | Task creates new web application for specified web site in iis.                      |
| [CreateWebSiteTask][RunProgramTask]              | Task creates new web site in iis.                                                    |
| [AddWebSiteBindingTask][RunProgramTask]          | Task compiles specified solution.                                                    |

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