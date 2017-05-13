Build script fundamentals
=========================

Build script
------------

Each build script should inherit from DefaulBuildScript class. Two abstact methods from DefaultBuildScript have to be implemented.

- ConfigureTargets: Here you can create new targets that will perform specific work.

- ConfigureBuildProperties: Here you can set various build properties which can be shared between multiple tasks and custom code.

Empty build script example

    #!c#


    public class BuildScript : DefaultBuildScript
    {
        protected override void ConfigureBuildProperties(IBuildPropertiesContext context)
        {
        }

        protected override void ConfigureTargets(ITaskContext session)
        {
        }
    }

Targets
-------

Targets are used to perform specific work in a specific order. A target can for example execute flubu built in tasks like a task for compiling the solution or it can execute some custom code. Target can also have dependencies on other targets.

### Create a new Target

Following code will create a new target that will execute a built in task.

    #!c#
    protected override void ConfigureTargets(ITaskContext context)
    {
          context.CreateTarget("Compile")
             .SetDescription("Compiles the solution")
             .AddTask(x => x.CompileSolutionTask());
    }

### Tasks

Tasks are divided in tasks and core tasks. tasks can be executed in .net and .net core projects. Core tasks can only be executed in .net core projects.

Following example executes 2 core tasks in a target. Order of execution is the same as specified in code.

    #!c#
    context.CreateTarget("Build")
        .AddCoreTask(x => x.Restore())
        .AddCoreTask(x => x.Build());

### Custom code

Following example executes some custom code. You can also use built in flubu tasks in custom code as shown in example.

    #!c#

     protected override void ConfigureTargets(ITaskContext context)
     {
         context.CreateTarget("Example")
             .Do(CustomCodeExample);
     }

     private static void CustomCodeExample(ITaskContext context)
     {
         Console.WriteLine("Dummy custom code");
         context.Tasks().NUnitTaskForNunitV3("project name").Execute(context);
     }

### Target dependencies

Target can have dependencies on other targets. All dependenies will be executed before target in the specified order.

When targetC is executed target’s will be executed in the following order: TargetB, TargetA, TargetC

    #!c#

      var targetA = context.CreateTarget("TargetA");
      var targetB = context.CreateTarget("TargetB");
      var targetC = context.CreateTarget("TargetB")
          .DependsOn(targetB, targetA);

### Async execution of tasks, customCode and dependencies

<ul>
<li>
Tasks can be executed asynchrounously with AddTaskAsync or AddCoreTaskAsync method.

</li>
<li>
Custom code can be executed asynchrounosly with DoAsync method.

</li>
<li>
Dependencies can be executed asynchrounosly with DependsOnAsync method.

</li>
</ul>
Following target executes 3 tasks asynchorunusly.

    #!c#

     session.CreateTarget("run.tests")
         .AddTaskAsync(x => x.NUnitTaskForNunitV3("TestProjectName1"))
         .AddTaskAsync(x => x.NUnitTaskForNunitV3("TestProjectName1"))
         .AddTaskAsync(x => x.NUnitTaskForNunitV3("TestProjectName3"));

Async and sync methods can also be mixed

    #!c#

     session.CreateTarget("async.example")
         .AddTaskAsync(x => x.NUnitTaskForNunitV3("TestProjectName1"))
         .AddTaskAsync(x => x.NUnitTaskForNunitV3("TestProjectName1"))
         .Do(SomeCustomMethod)
         .DoAsync(SomeCustomAsyncMethod2)
         .DoAsync(SomeCustomAsyncMethod3);

The code above will first execute 2 nunit tasks asynchrounusly and wait for both tasks to finish. Then it will Execute SomeCustomMethod synchrounosly. After it is Finished Code from SomeCustomAsyncMethod2 and SomeCustomAsyncMethod3 will be executed asynchrounosly.

### Other features

-   TaskExtensions and CoreTaskExtensions methods: Contains various task / core task extensions for even easier writing of build script. See code documentation for more details on task extensions.
-   SetAsDefault method: When applied to target that target is runned by default if no target is specified when running the script with runner.
-   SetAsHidden method: When applied to target that target is not shown in help and it can only be run as other target dependecie.
