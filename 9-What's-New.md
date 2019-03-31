Notable FlubuCore changes by release. See [release notes](https://github.com/flubu-core/flubu.core/blob/master/FlubuCore.ProjectVersion.txt) for full set of changes.

## FlubuCore 3.1.0
- Added IncludeFromDirectoryAttribute: Attribute adds all .cs files from specified directory. With second optional parameter you can include subdirectories. 

```c#
[IncludeFromDirectory(@".\Helpers")]
public class BuildScript : DefaultBuildScript
{
}
 ```
- AssemblyFromDirectoryAttribute: When added on script class FlubuCore should add all assemblies from specified directory to script.

```c#
    [AssemblyFromDirectory(@".\Lib")]
    public class BuildScript : DefaultBuildScript
    {
    }
```
- Load base script class automatically. Must be in same directory as script.


- Improved collored console logging by wrapping strings of the output in ANSI codes that instruct the terminal to color the string based on the interpreted code.

- Allow namespaces in included cs files. Executing script does not fail anymore if included cs file contain namespace.

## FlubuCore 3.0.0
- Resolve nuget packages from build script csproj file automatically. No need for directives in build scripts anymore when executing script that is in project. For standalone scripts you still need directives.
- Load referenced libraries from build csproj file automatically. No need for directives in build scripts anymore when executing script that is in project. For standalone scripts you still need directives.
- All nuget dependencies are loaded automatically.
- Added GitVersionTask: GitVersion is a tool to help you achieve Semantic Versioning on your project. [Documentation](https://gitversion.readthedocs.io/en/latest/)

```C#
  context.CreateTarget("Example")
         .AddTask(x => x.GitVersionTask());
```
- Automatic load of build script partial classes. Partial classes have to be in same directory as build script.
- Automatic update of FlubuCore web api to new version. Just navigate to /UpdateCenter
- Added small web app to FlubuCore web api for executing scripts. Navigate to /Script
- Pass console and config arguments to targets defined with attribute
```C#
 [Target("ExampleTarget", "Default string")]     
 [Target("ExampleTarget2", "Default2 string")]
 public void Example(ITarget target, [FromArg("e")]string Example)
 {
     target.Do(x => { x.LogInfo(boo });
 }
```

`dotnet flubu ExampleTarget -e=Hello`

or

`dotnet flubu ExampleTarget -Example=Hello`

- load assembly references, nuget references through script class attributes. Alternative to directives.

```C#
[Assembly(@".\packages\Newtonsoft.Json.9.0.1\lib\net45\Newtonsoft.Json.dll")]
[NugetPackage("Newtonsoftjson", "11.0.2")]
[Reference("System.Xml.XmlDocument, System.Xml, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089")]
public class BuildScript : DefaultBuildScript
{
}
```
- Added Must method to target fluent interface. Condition in must will have to be meet otherwise target execution will fail before any task get executed.

- Option to execute custom code before each target execution(target dependencies are excluded). Just override following methods:

```C#
 protected override void BeforeTargetExecution(ITaskContext context)
  {
  }

  protected override void AfterTargetExecution(ITaskContext context)
  {
  }
```

- Colored console logging

```C#
  public void Example(ITaskContext context)
    {
        context.LogInfo("Some text", ConsoleColor.DarkGray, ConsoleColor.DarkMagenta);
        context.LogInfo("Some Text2", ConsoleColor.Blue);
        context.LogError("Error", ConsoleColor.Blue);
    }
```

 - FetchVersionFromExternalSourceTask now supports following build systems : Bamboo, Bitrise, ContinousCl, Jenkins, TFS, TeamCity, TravisCI.

- CompileSolutionTask: support for VS2019 
- Restoring of nuget packages has fallback to msbuild now if dotnet core sdk is not installed

## FlubuCore 2.14.0

- Add support for interactive task members. 

Example:

        protected override void ConfigureTargets(ITaskContext context)
        {
             context.CreateTarget("Example")
                    .AddTask(x => x.CompileSolutionTask()
                        .Interactive(m => m.BuildConfiguration("default value if interactive mode disabled or value is 
                         passed as argument."), consoleText: "Enter build configuration:"));

            context.CreateTarget("Example2")
                .SetAsDefault()
                .Do(Example2, 
                     "default value if interactive mode disabled or value is passed as argument", 
                      options => { options.Interactive(m => m.Param, "-test", consoleText: "Enter example value to print to console:"); });
        }

        private static void Example2(ITaskContext context, string value)
        {
            context.LogInfo($"Entered: {value}");
        }

If u run target Example2 from console u will be prompted by Flubu to enter value which will be then printed to console.

- Flubu now supports cleanup actions when hitting control + c.. If u want that cleanup actions are performed You have to explicitly set parameter in task Finally method or in group parameter.

Bellow is example in which FlubuCore performs specified cleanup actions when hitting control + c or control + break (two optional parameters with true value are added)

     context.CreateTarget("run.postgres")
            .SetAsDefault()
            .Group(
                target =>
                {
                    target
                        .AddTaskAsync(task =>
                            task
                                .DockerTasks()
                                .Run("postgres:10.5", string.Empty)
                                .Finally(innerContext => innerContext.LogInfo("Testing1"), true));
                }, innerContext => { innerContext.LogInfo("Testing2"); },
                cleanUpOnCancel: true);  

## FlubuCore 2.12.0 
- Added Git tasks:Clone, Pull Add, Commit, Push, Tag, RemoveFilesTask
            
          context.Tasks().GitTasks().Commit();

- Added Docker tasks: Build, Run, Stop, RemoveContainer, RemoveImage   

          context.Tasks().DockerTasks().Build(".");

## FlubuCore 2.11.0
- [FlubuCore cake plugin](https://github.com/flubu-core/FlubuCore.CakePlugin) which allows you to use any cake addin in FlubuCore.
- Added FlubuCore specific code analyzers. Added target parameter analyzers when specifing target's with Target attribute. Added FromArg attribute analyzer.
- Greatly improved performance for .net core.
- Improved nuget package resolving performance.

## FlubuCore 2.10.0
- Json configuration file can now be specified by machine name. FlubuSettings.{MachineName}.Json
- Added WaitForDebugger task context extension.

## FlubuCore 2.9.0
- Added support for referencing a nuget package in build script. https://github.com/flubu-core/flubu.core/wiki/2-Build-script-fundamentals#Referencing-nuget-packages
- Added support for debugging the script by attaching flubu process to the debuger. https://github.com/flubu-core/flubu.core/wiki/6-Writing-build-script-tests,-debuging-and-running-flubu-tasks-in-other-applications

## FlubuCore 2.8.2 

- FlubuCore is now available as .net core global tool. `dotnet tool install --global FlubuCore.GlobalTool`
- Flubu dotnet cli tool and web api is now available for .net core 2.1.
- Console arguments, configuration properties, enviroment variables can now be passed to script properties with FromArg attribute. Property doesn't need to have attribute. Argument key in that case is same as the property name.

      public class SimpleScript : DefaultBuildScript
      {
        [FromArg("-sn", "If true app is deployed on second node. Otherwise not.")]
        public bool deployOnSecondNode { get; set; }

        protected override void ConfigureBuildProperties(IBuildPropertiesContext context)
        {
        }

        protected override void ConfigureTargets(ITaskContext context)
        {
            context.CreateTarget("Deploy.Exapmle")
                .AddTask(x => x.FlubuWebApiTasks().GetTokenTask("user", "pass").SetWebApiBaseUrl("noade1Url"))
                .AddTask(x => x.FlubuWebApiTasks().UploadPackageTask("packageDir", "*.zip"))
                .AddTask(x => x.FlubuWebApiTasks().ExecuteScriptTask("Deploy", "DeployScript.cs"))
                .Group(target =>
                    {
                    target.AddTask(x => x.FlubuWebApiTasks().GetTokenTask("user", "pass").SetWebApiBaseUrl("noade2Url"))
                               .AddTask(x => x.FlubuWebApiTasks().UploadPackageTask("packageDir", "*.zip"))
                               .AddTask(x => x.FlubuWebApiTasks().ExecuteScriptTask("Deploy", "DeployScript.cs"));
                     },
                     when: c => deployOnSecondNode);
         }
       }

You could then pass argument to property like so:

`Dotnet flubu Deploy.Example -sn=true`

- Target's can now be defined with attribute on method.

        [Target("targetName", "a", "b")]
        [Target("targetName2", "c", "d")]
        [Target("targetName3", "e", "f")]
        public void Example(ITargetFluentInterface target, string source, string destination)
        {
                target.AddTask(x => x.CopyFileTask(source, destination, true));
        }

## Flubu 2.7.0
- Added Xunit task - For running xunit tasks with xunit console runner.
- WebApi: Option to include flubu web api server logs into ExecuteScript response.
- WebApi: Option to include StackTrace to error response.
- Added Build system providers - You can acces various build, commit... information for various build systems (such as Jenkins, TeamCity, AppVeyor, Travis...) 

      protected override void ConfigureTargets(ITaskContext context)
      {
            bool isLocalBuild = context.BuildSystems().IsLocalBuild;
            var gitCommitId = context.BuildSystems().Jenkins().GitCommitId;
      }

-  Added conditonal task execution with when cluase on single task (see bellow for group of tasks)

       context.CreateTarget("Example")
            .AddTask(x => x.CompileSolutionTask())
            .AddTask(x => x.PublishNuGetPackageTask("packageId", "pathToNuspec"))
                .When(c => c.BuildSystems().Jenkins().IsRunningOnJenkins);

- Added finally block on single task. Finally block acts just like finally in try catch  (see bellow for group of tasks)

       context.CreateTarget("Example")
            .AddTask(x => x.CompileSolutionTask())
            .AddTask(x => x.PublishNuGetPackageTask("packageId", "pathToNuspec")
                .Finally(c => c.Tasks().DeleteFilesTask("pathtoNuspec", "*.*", true).Execute(c)));

- Added onError block on single task.  You can perform some custom action when error occures on single task(see bellow for group of tasks)

       context.CreateTarget("Example")
            .AddTask(x => x.CompileSolutionTask())
            .AddTask(x => x.PublishNuGetPackageTask("packageId", "pathToNuspec")
                .OnError((c, ex) => c.Tasks().DeleteFilesTask("pathtoNuspec", "*.*", true).Execute(context)));

-  Added conditonal task execution with When clause on group of tasks.

       protected override void ConfigureTargets(ITaskContext context)
       {
             context.CreateTarget("Example")
            .AddCoreTask(x => x.Build())
            .Group(
                target =>
                {
                    target.AddCoreTask(x => x.Pack());
                    target.AddCoreTask(x => x.NugetPush("pathToPackage"));
                },
                when: c => !c.BuildSystems().Jenkins().IsRunningOnJenkins);
        }

- Finally on group of tasks: Added onFinally block on group of tasks. onFinally acts just like finally in try/catch.

        context.CreateTarget("Example")
                .AddCoreTask(x => x.Build())
                .Group(
                    target =>
                    {
                        target.AddCoreTask(x => x.Pack());
                        target.AddCoreTask(x => x.NugetPush("pathToPackage"));
                    },
                    onFinally: c =>
                    {
                        c.Tasks().DeleteFilesTask("pathToNupkg", "*.*", true).Execute(c);
                    });
- OnError on group of tasks:  You can perform some custom action when error occures in any of tasks that are in group.

        context.CreateTarget("Example")
            .AddCoreTask(x => x.Build())
            .Group(
                target =>
                {
                    target.AddCoreTask(x => x.Pack());
                    target.AddCoreTask(x => x.NugetPush("pathToPackage"));
                },
                onError: (c, error) =>
                {
                   //// some custom action when error occures in any of the task in group.
                });

## Flubu 2.6.0

- Added option to add multiple tasks, dependencies With (anonimous) method to target with Do method.

        protected override void ConfigureTargets(ITaskContext context)
        {
            context.CreateTarget("deploy.PreProduction")
                .Do(Deploy, @"C:\Web", "AppPool_Preprod", "PreProduction");

            context.CreateTarget("deploy.Production")
                .Do(Deploy, @"d:\Web", "AppPool_Prod", "Production");
        }

        public void Deploy(ITargetFluentInterface target, string deployPath, string appPoolName, string enviromentName)
        {
            target.AddTask(x => x.IisTasks().ControlAppPoolTask(appPoolName, ControlApplicationPoolAction.Stop))
                .Do(UnzipPackage)
                .AddTask(x => x.DeleteDirectoryTask(deployPath, false).Retry(30, 5000))
                .AddTask(x => x.CreateDirectoryTask(deployPath, false))
                .AddTask(x => x.CopyDirectoryStructureTask(@"Packages\WebApi", deployPath, true))
                .AddTask(x => x.IisTasks().ControlAppPoolTask(appPoolName, ControlApplicationPoolAction.Start));
        }

## Flubu 2.5.0

- Added create HttpClient task.

## Flubu 2.4.0
- Added BuildScriptEngine for writing build script tests, build script debuging and executing flubu tasks in other .net (core) applications. See example: https://github.com/flubu-core/examples/blob/master/NetCore_csproj/BuildScript/BuildScriptTests.cs

## Flubu 2.3.0
- Option to pass through arguments to tasks

        context.CreateTarget("ExampleTarget")
            .AddTask(x => x.CompileSolutionTask()
                .ForMember(m => m.BuildConfiguration("Release"), "c"));

        //// alternatively you can get argument value like this:
        string configuraiton = context.ScriptArgs["c"];

You can execute target with -c argument:

`build.exe ExampleTarget -c=Debug`

You can also set value in configuration file (flubusettings.json) or through enviroment variable. See https://github.com/flubu-core/flubu.core/wiki/2-Build-script-fundamentals#Script-arguments for more info.

## Flubu 2.0.0

- Added support for multiple target execution in script runner.
- Added task for executing powershell scripts.
- Added NunitWithDotCover task.
- Added option to get predefined build properties - See build script fundamentals for more info.