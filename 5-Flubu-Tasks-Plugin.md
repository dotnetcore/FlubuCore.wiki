You can write your own tasks for flubu and extend flubu fluent interface with them.

When fluent interface will be extended with our custom task you could simply add it to the target or execute it with Do task with the following code 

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
            .ExampleFluentInterface("some example message from plugin")
    }
```


 