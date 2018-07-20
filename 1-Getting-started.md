# Table of Contents
* [Getting started .net](#Gettingstarted.net)
   * [Requirements .net](#Requirements.net)
   * [Installation .net](#Installation.net)
   * [Write and run your first build script in .net](#write-and-run)
   * [Run build script](#run-build-script)
* [Getting started .net core](#Getting-started-.net-core)
   * [Requirements .net core](#Requirements-.net-core)
   * [Installation .net core](#Installation-.net-core)
   * [Write and run your first build script in .net core](#Write-and-run-your-first-build-script-in-.net-core)
   * [Run build script Core](#Run-build-script-Core)
   * [Run build script with .NET core global tool](#Run-build-script-core-with-global-tool)
# Getting started .net
## Requirements.net

Build script project where FlubuCore is referenced must target .NET framework 4.62 or greater. If that is not possible you can use Flubu version 2.64 or less which only requires .NET Framework 4.0. To run build script with FlubuCore runner .net runtime 4.0 or greater is required.

<a name="Installation.net"></a>
## Installation .net

-   Add new project to solution e.g. BuildScript
-   Add **FlubuCore.Runner** reference to project with nuGet. This will add reference To FlubuCore.dll, add BuildScript.cs (build script template) to project and it will also add build.exe for running the buildscript.

<a name="write-and-run"></a>
## Write and run your first build script in .net 

Modify BuildScript.cs with the following code. Change solution name to yours.

Following code adds compile target to flubu commands. Compile target compiles the solution.
   
    using FlubuCore.Context;
    using FlubuCore.Scripting;

    public class BuildScript : DefaultBuildScript
    {
        protected override void ConfigureBuildProperties(IBuildPropertiesContext context)
        {
            context.Properties.Set(BuildProps.ProductId, "FlubuExample");
            context.Properties.Set(BuildProps.ProductName, "FlubuExample");
            context.Properties.Set(BuildProps.SolutionFileName, "FlubuExample.sln");
            context.Properties.Set(BuildProps.BuildConfiguration, "Release");
        }

        protected override void ConfigureTargets(ITaskContext session)
        {
            var compile = session.CreateTarget("compile")
                .SetDescription("Compiles the solution.")
                .AddTask(x => x.CompileSolutionTask());
        }
    }

<a name="run-build-script"></a>
### Run build script 

- Open cmd and navigate to buildscript project directory.

- Run build.exe help. There you will see besides default commands the compile command that we just added.

- Run build.exe compile. It will compile your solution.

This is very basic build script just for you to see how simple it is to get you started. FlubuCore has to offer a lot more of amazing features. Read more about them at [Build script fundamentals] 
alternatively you can take a look at [.net example] and see most of main features in action. 

<a name="Getting-started-.net-core"></a>
# Getting started .net core

<a name="Requirements-.net-core"></a>
## Requirements .net core


Build script project where FlubuCore is referenced must target .NETStandard 1.6 or greater.

<a name="Installation-.net-core"></a>
## Installation .net core


-   Add new project to solution e.g. BuildScript
-   Add **FlubuCore** Reference to project with NuGet.

<a name="Write-and-run-your-first-build-script-in-.net-core"></a>
## Write and run your first build script in .net core


Add BuildScript.cs file to buildscript projetct and add Following code.

Following code adds compile target to flubu commands. Compile target compiles the solution.

    public class MyBuildScript : DefaultBuildScript
    {
        protected override void ConfigureBuildProperties(IBuildPropertiesContext context)
        {
            context.Properties.Set(BuildProps.CompanyName, "Flubu");
            context.Properties.Set(BuildProps.CompanyCopyright, "Copyright (C) 2010-2016 Flubu");
            context.Properties.Set(BuildProps.ProductId, "FlubuCoreExample");
            context.Properties.Set(BuildProps.ProductName, "FlubuCoreExample");
        }
        protected override void ConfigureTargets(ITaskContext session)
        {
             var compile = context.CreateTarget("compile")
               .SetDescription("Compiles the solution.")
               .AddCoreTask(x => x.Build("FlubuExample.sln"));
        }
<a name="Run-build-script-Core"></a>
### Run build script Core

- Add FlubuCore as Dotnet tool to csproj or xproj(project.json).

csproj:

`<ItemGroup>
    <DotNetCliToolReference Include="dotnet-flubu" Version="1.7.0" />
  </ItemGroup>`

project.json:

`"tools": {
        "dotnet-flubu": {
            "version": "1.7.0"          
        }
    }`

- Run `dotnet restore`. It will restore dotnet-flubu package and add it to dotnet tool commands.

- Run `dotnet flubu help`. There you will see besided default commands the compile command that we just added.

- Run `dotnet flubu compile` It will compile your solution.

<a name="Run-build-script-core-with-global-tool"></a>
### Run build script with .NET core global tool

- .net core sdk 2.1.300 or greater must be installed.
- Install flubu global tool: `dotnet tool install --global FlubuCore.GlobalTool`
- Run `flubu compile` where build script is located. It will compile your solution.

This is very basic build script just for you to see how simple it is to get you started. FlubuCore has to offer a lot more of amazing features. Read more about them at [Build script fundamentals] 
alternatively you can take a look at [.net core example] and see most of main features in action.

  [csproj.png]: https://bitbucket.org/repo/Bnjqgy/images/3977856142-csproj.png
  [projectjson.png]: https://bitbucket.org/repo/Bnjqgy/images/2485583270-projectjson.png
  [Flubu examples]: https://github.com/flubu-core/examples
  [Build script fundamentals]:  https://github.com/flubu-core/flubu.core/wiki/2-Build-script-fundamentals
  [.net example]: https://github.com/flubu-core/examples/blob/master/MVC_NET4.61/BuildScripts/BuildScript.cs
  [.net core example]: https://github.com/flubu-core/examples/blob/master/NetCore_csproj/BuildScript/BuildScript.cs