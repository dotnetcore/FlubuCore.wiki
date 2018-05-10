## Flubu 2.7.0

- Added Build system providers - You can acces various build, commit... information for various build systems (such as Jenkins, TeamCity, AppVeyor, Travis...) 

      protected override void ConfigureTargets(ITaskContext context)
      {
            bool isLocalBuild = context.BuildSystems().IsLocalBuild;
            var gitCommitId = context.BuildSystems().Jenkins().GitCommitId;
      }

- Targets: Added conditonal task execution with When clause.

       protected override void ConfigureTargets(ITaskContext context)
       {
            context.CreateTarget("Example")
                .AddTask(x => x.CompileSolutionTask())
                .When(
                    c =>
                    {
                        return !c.BuildSystems().IsLocalBuild;
                    },
                    target =>
                    {
                        target.AddTask(x => x.PublishNuGetPackageTask("examplePackageId", "nuspecFileName"));
                    });
        }