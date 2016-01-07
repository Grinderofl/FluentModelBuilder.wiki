In order to understand scope, one must first understand how Entity Framework builds the model internally.

There are three stages to this process: First, Entity Framework applies ModelInitializedConventions, then it uses injected `IDbSetFinder` in `ModelSource` to pick up entities described through `DbSet` property types, and finally applying ModelBuiltConventions. This means that anything in `OnModelCreating` of the `DbContext` will overwrite FluentModelBuilder configurations applied through ModelInitializedConventions, but anything applied through ModelBuiltConventions will overwrite `OnModelCreating`.

There are two scopes identified - PreModelCreating and PostModelCreating. Those are run before- and after- `OnModelCreating`, respectively.

The default scope is `PreModelCreating`, which means FluentModelBuilder will respect `OnModelCreating` overrides.

To specify scope, use the `Scope` method of AutoModelBuilder, like this:
```c#
From.AssemblyOf<T>(config).Scope(BuilderScope.PostModelCreating)
```