Build script runner
===================

In .net you run flubu build scripts with console application build.exe. Add Flubu.Runner nuget to get the console application.

In .net core you run flubu build scripts with dotnet command line tool. Add FlubuCore nuget. You also have to add dotnet-flubu as dotnet cli tool reference to project. How to add it as dotnet cli tool see Getting started section.

You can also use dotnet flubu cli tool for executing buildscript for .net projects and you can also use build.exe to execute buildscript for .net core projects but then you are restricted to windows OS.

Usage
-----

.net core usage: dotnet flubu {TargetToExecute} {Command arguments}

.net usage: build.exe {TargetToExecute} {Command arguments}

#### Multiple target execution

.net core usage: dotnet flubu {TargetToExecute} {TargetToExecute2} {TargetToExecute3...} {Command arguments}

.net usage: build.exe {TargetToExecute} {TargetToExecute2} {TargetToExecute3...}{Command arguments}

### Commands

-?|-h|--help | Displays flubu help

-s|--script &lt;SCRIPT\_PATH&gt; | Path to build script .cs file. You dont need to specify path if build script is at default location with default name. Default locations are listed bellow.

-o|--output &lt;OUTPUT\_DIR&gt; | Directory in which to find the binaries to be run
 
--debug |  Displays exception stack trace

### Targets and target specific help

List all targets:
build.exe help

dotnet flubu help

Target specific help.:

build.exe {TargetName} help

dotnet flubu {TargetName} help

It displays all tasks with description that will be executed. It also displays which argument can be passed through to target with argument description. 

### Examples

build.exe compile -s=Scripts\\MyBuildscript.cs

dotnet flubu compile -s=Scripts\\MyBuildscript.cs

dotnet flubu --help

### Default build script locations

- “buildscript.cs”

- “deployscript.cs”

- “buildscript\\buildscript.cs”

- “buildscript\\deployscript.cs”

- “buildscripts\\buildscript.cs”

- “buildscripts\\deployscript.cs”