Build script runner
===================

In .net you run flubu build scripts with console application build.exe. Add Flubu.Runner nuget to get the console application.

In .net core you run flubu build scripts with dotnet command line tool or global tool. Add FlubuCore nuget. You also have to add dotnet-flubu as dotnet cli tool reference to project. How to add it as dotnet cli tool see getting started section.

Usage
-----

.net core usage: `dotnet flubu {TargetToExecute} {Flubu options} {build script arguments}`

.net core global tool usage: `flubu {TargetToExecute} {Flubu options} {build script arguments}`

.net usage: build.exe `{TargetToExecute} {Flubu options} {build script arguments}`

#### Multiple target execution

.net core usage: dotnet flubu {TargetToExecute} {TargetToExecute2} {TargetToExecute3...} {Options}

.net usage: build.exe {TargetToExecute} {TargetToExecute2} {TargetToExecute3...} {Options}

### Flubu options

-?|-h|--help | Displays flubu help.

-s|--script=&lt;SCRIPT\_PATH&gt; | Path to build script .cs file. You dont need to specify path if build script is at default location with default name. Default locations are listed bellow.
 
--debug |  Displays exception stack trace.

-cf|--configurationFile=&lt;PathToConfigFile&gt; | Path to the flubu json configuration file. If not specified configuration is readed by default from FlubuSettings.json.

-ass=&lt;PathToDirectory&gt; | Directory to search assemblies to include automatically in script (Assemblies in subdirectories are also loaded). If not specified assemblies are loaded by default from FlubuLib directory. Multiple directories can be specified. 

### Targets and target specific help

List all available targets:

`build.exe help`

`dotnet flubu help`

Target specific help:

`build.exe {TargetName} help`

`dotnet flubu {TargetName} help`

It displays all tasks with description that will be executed by target. It also displays which argument(with description) can be passed through to specific task in target. 

### Examples

`build.exe compile -s=Scripts\\MyBuildscript.cs`

`dotnet flubu compile -s=Scripts/MyBuildscript.cs`

`dotnet flubu --help`

### Default build script locations

- “BuildScript.cs”

- “DeployScript.cs”

- “BuildScript/BuildScript.cs”

- “buildscript/deployscript.cs”

- “buildscripts/buildscript.cs”

- “buildscripts/deployscript.cs”