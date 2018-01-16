You can write your own tasks for flubu and extend flubu fluent interface with them.

When fluent interface will be extended with your custom task you could simply add it to the target or execute it with Do task with the following example code:

```c# 
protected override void ConfigureTargets(ITaskContext context)
{
     context.CreateTarget("FlubuPlugin.Example")
        .SetAsDefault()
        .Do(DoPluginExample);

    context.CreateTarget("FlubuPlugin.Example2")
        .AddTask(x => x.ExampleFlubuPluginTask());
}

private void DoPluginExample(ITaskContext context)
{
    context.Tasks().ExampleFlubuPluginTask()
        .ExampleFluentInterface("some example message from plugin").Execute(context);
}
```

* Create new project in vs FlubuCore.{PluginName}
* Add task and implement it. Following code shows implementation of example flubu plugin task.

```c#    
    public class ExampleFlubuPluginTask : TaskBase<int, ExampleFlubuPluginTask>
    {
        private string _message;

        protected override string Description { get; set; }

        public ExampleFlubuPluginTask ExampleFluentInterface(string message)
        {
            _message = message;
            return this;
        }

        protected override int DoExecute(ITaskContextInternal context)
        {
            //// write task logic here.
            context.LogInfo(!string.IsNullOrEmpty(_message) ? _message : "Just some dummy code");

            return 0;
        }
    }
```
* Then you need to write an extension method to add the task to flubu fluent interface. Extension method for our example task:

```C#
using FlubuCore.PluginExample;

namespace FlubuCore.Context.FluentInterface.Interfaces
{
   public static class TaskFluentInterfaceExtension
    {
        public static ExampleFlubuPluginTask ExampleFlubuPluginTask(this ITaskFluentInterface flubu)
        {
            return new ExampleFlubuPluginTask();
        }
    }
}
```
* You can ofcourse add task to ICoreTaskFluentInterface,  ICoreTaskFluentInterface, ITaskExtensionsFluentInterface or    
  ICoreTaskExtensionsFluentInterface.
* Add the FlubuCore.ExamplePlugin assembly to FlubuLib directory so that the assembly get's loaded automatically when flubu script is executed or add #ass directive to build script. For more information see BuildScript fundamentals on wiki.
* We would be veru glad if you add your plugin to the nuget repository. It would be great if the plugin name would start 
  with FlubuCore so others can find it. It would be also very convinient that nuget copies assembly automatically to 
  FlubuLib directory so that the user who uses the plugin can just start using your plugin.

* you can see whole example plugin code [here](https://github.com/flubu-core/examples/tree/master/FlubuCustomTaskPluginAndLoadAssembliesFromDirectoryExample)
 