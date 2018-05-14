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
            context.CreateTarget("deployBobPreProduction")
                .Do(Deploy, @"C:\Web", "AppPool_Preprod", "PreProduction");

            context.CreateTarget("deployBobProduction")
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

- Added create HttpClient task to target fluent interface AddTask method.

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