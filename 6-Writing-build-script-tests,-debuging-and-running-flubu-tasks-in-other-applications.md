### Writing build script tests and debuging build script through test

Wiki coming soon. Meanwhile see simple test to get you started: https://github.com/flubu-core/examples/blob/master/NetCore_csproj/BuildScript/BuildScriptTests.cs

If needed you can debug build script through test.

### Debuging by attaching to running process
You can debug build script by attaching debuger to Flubu process. Because Flubu alters build script slightly you have to disable option 'Require source code files to exactly match the original version' in visual studio.
Option can be found under Tools->Options->Debugging->General->Require source code files to exactly match the original version.
