=Build script runner=
- [Paste Your Document In Here](#paste-your-document-in-here)
  * [And a table of contents](#and-a-table-of-contents)
  * [On the right](#on-the-right)
In .net you run flubu build scripts with console application build.exe. Add Flubu.Runner nuget to get the console application.

In .net core you run flubu build scripts with dotnet command line tools. Add dotnet-flubu nuget. You also have to add it as dotnet cli tool reference to project. How to add it as dotnet cli tool see Write Your first build script section.

You can also use dotnet flubu cli tool for executing buildscript for .net projects and you can also use build.exe to
execute buildscript for .net core projects but then you are restricted to windows OS.

== Usage == 
.net core usage: dotnet flubu {TargetToExecute} {Command arguments}

.net usage: build.exe {TargetToExecute} {Command arguments}

=== Commands ===

-?|-h|--help | Diplays flubu help

-s|--script <SCRIPT_PATH> | Path to build script .cs file. You dont need to specify path if build script is at default location with default name. Default locations are listed bellow.

-o|--output <OUTPUT_DIR>, Directory in which to find the binaries to be run

=== Examples ===
build.exe compile -s=Scripts\MyBuildscript.cs

dotnet flubu compile -s=Scripts\MyBuildscript.cs

dotnet flubu --help

=== Default build script locations ===

- "buildscript.cs"

- "deployscript.cs"

- "buildscript\buildscript.cs"

- "buildscript\deployscript.cs"

- "buildscripts\buildscript.cs"

- "buildscripts\deployscript.cs"