=Getting started .net =
##### Table of Contents  
[Headers](#headers)  
[Emphasis](#emphasis)  
...snip...    
<a name="headers"/>
## Headers
== Requirements .net ==

Build script project where FlubuCore is referenced must target .NET Framework 4.6 or greater. If that is not possible you can use Flubu version 2.64 or less which only requires .NET Framework 4.0.

== Installation .net ==
* Add new project to solution e.g. BuildScript
* Add **FlubuCore.Runner** Reference to project with NuGet. This will add Reference To FlubuCore.dll, Add BuildScript.cs (build script template) to project and it will also add build.exe for running the buildscript.

==Write and run your first build script in .net ==

Modify BuildScript.cs with the Following code. Change solution name to yours.
##Emphasis
 Following code adds compile target to flubu commands. Compile target compiles the solution.

{{{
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

}}}

=== Run build script
- Open cmd and navigate to buildscript project directory.

- Run build.exe help. There you will see besides default commands the compile command that we just added.

- Run build.exe compile. It will compile your solution.

See examples at [[Flubu examples|https://bitbucket.org/zoroz/flubu.core.examples]]
=Getting started .net core =

== Requirements .net core ==

Build script project where FlubuCore is referenced must target .NETStandard 1.6 or greater. 

== Installation .net core ==
* Add new project to solution e.g. BuildScript
* Add **dotnet-flubu** Reference to project with NuGet.

==Write and run your first build script in .net core==

Add BuildScript.cs file to buildscript projetct and add Following code.

 Following code adds compile target to flubu commands. Compile target compiles the solution.

{{{
public class MyBuildScript : DefaultBuildScript
{
    protected override void ConfigureBuildProperties(IBuildPropertiesContext context)
    {
        context.Properties.Set(BuildProps.CompanyName, "Flubu");
        context.Properties.Set(BuildProps.CompanyCopyright, "Copyright (C) 2010-2016 Flubu");
        context.Properties.Set(BuildProps.ProductId, "FlubuCoreExample");
        context.Properties.Set(BuildProps.ProductName, "FlubuCoreExample");
    }

    protected override void ConfigureTargets(ITaskContext context)
    {
        context
            .CreateTarget("compile")
            .SetDescription("Compiles the VS solution")
            .AddCoreTask(x => x.ExecuteDotnetTask("restore"))
            .TaskExtensions().DotnetBuild();
    }
}
}}}

=== Run build script
- Add FlubuCore as Dotnet tool to csproj or xproj(project.json).

csproj:

{{https://bitbucket.org/repo/Bnjqgy/images/3977856142-csproj.png|csproj.png}}

project.json:

 {{https://bitbucket.org/repo/Bnjqgy/images/2485583270-projectjson.png|projectjson.png}}

- Run dotnet restore. It will restore dotnet-flubu package and add it to dotnet tool commands. 

- Run dotnet flubu help. There you will see besided default commands the compile command that we just added.

- Run dotnet flubu compile It will compile your solution.

See examples at [[Flubu examples|https://bitbucket.org/zoroz/flubu.core.examples]]