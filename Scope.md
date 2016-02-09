Scope defines when the configuration should be applied by FluentModelBuilder.

In order to understand scope, one must first understand how Entity Framework builds the model internally.

There are two stages to this process: First, EFCore applies injected `IDbSetFinder` in `ModelSource` to pick up entities described via `DbSet` property types, and then uses injected `IModelCustomizer` to apply `OnModelCreating` function. 

FluentModelBuilder replaces this with its own `AutoModelCustomizer`, which defines two scopes: `PreModelCreating` and `PostModelCreating`. Those are run before and after `OnModelCreating`, respectively.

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