Scope defines when the configuration should be applied by FluentModelBuilder.

In order to understand scope, one must first understand how Entity Framework builds the model internally.

There are three stages to this process: First, Entity Framework applies ModelInitializedConventions, then it uses injected `IDbSetFinder` in `ModelSource` to pick up entities described through `DbSet` property types, and finally applying ModelBuiltConventions. This means that anything in `OnModelCreating` of the `DbContext` will overwrite FluentModelBuilder configurations applied through ModelInitializedConventions, but anything applied through ModelBuiltConventions will overwrite `OnModelCreating`.

There are two scopes therefore identified - PreModelCreating and PostModelCreating. Those are run before and after `OnModelCreating`, respectively.

The default scope is `PreModelCreating`, which means FluentModelBuilder will respect `OnModelCreating` overrides.

This is useful for scenarios like using IdentityDbContext, which applies its own mappings and configuration inside `OnModelCreating`, and any overrides towards its base properties would be ignored by default. To overwrite this, use PostModelCreating when overwriting identity entities.

To specify scope, use the `Scope` method of AutoModelBuilder, like this:
```c#
services.ConfigureEntityFramework(mappings =>
    mappings.Add(From
                 .AssemblyOf<T>(config)
                 .UseOverridesFromAssemblyOf<T>()
                 .Scope(BuilderScope.PostModelCreating)));
```