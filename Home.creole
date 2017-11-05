Flubu is A C# library for building projects and executing deployment scripts using C# code.
 
If u like flubu don't forget to give it a star and up vote on [[Stackoverflow-BuildTools|https://stackoverflow.com/questions/40890522/choice-for-build-tool-msbuild-nant-or-something-else/46776658#46776658]] so that the community get's bigger.



See flubu documentation at the right.

# Getting started - how to get started with flubu in .net and .net core. Write your first build script and execute it.
# Build script fundamentals - **Everyone should read this** as it contains list of features that flubu has to offer and describes how to use them. You can also see almost all features in action at [[Flubu examples.|https://github.com/flubu-core/examples]]
# Build runner - How to use flubu runner in .net  and dotnet-cli tool in .net core.
# Tasks - List of built-in tasks that flubu has to offer.
# Flubu examples - Build script and deploy script examples for .net and .net core.
# Web Api Getting started - Flubu web api can be used for executing scripts through web api. Mainly web api  is ment for automatic deployment remotely but it can be used for any flubu script execution. 

== Flubu main features / advantages ==

* Net Core support (works also on linux and macOS)
* Easy to learn because you write build script entirely in C#.
* Quite a lot of built in tasks (compile, running tests, managing iis, creating deploy package, publishing nuget packages...)
* You can write your own custom tasks or easily run external programs in script.
* Reference any .net library or c# code in buildscript
* Web api is available for flubu. Useful for automated deployments remotely

[[Release notes|https://github.com/flubu-core/flubu.core/blob/master/FlubuCore.ProjectVersion.txt]]

= Donations =
Please support the project and donate with PayPal

[[Donate 1€|https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=6AM64F76MHS6G]]

[[Donate 5€|https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=HRGK5DWTALFDC]]

[[Donate any amount | https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=EEPXW2GLAPPTL]]

= How do I get set up? =

* Clone repository
* run dotnet restore in cmd
* run dotnet flubu in cmd

= Contribution guidelines =

* Add a new issue as proposal
* Fork, Pull request.

= Who do I talk to? =

* Add a new issue if u have a question regarding flubu.