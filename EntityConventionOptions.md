## Entities

Entities are a central part of any Model. As they are added via a convention, it's easiest accessed via an extension method ```FluentModelBuilderOptions.Entities(Action<EntityConventionOptions> optionsAction)```

### ```EntityConventionOptions``` methods

| Method | Description |
| ------ | ---------------------- |
| ```Add<T>()``` | Adds single entity of type T to model |
| ```Add<T>(Action<EntityTypeBuilder<T>> builderAction = null)``` | Adds single entity of type T to model and configures it |
| ```Discover(Action<EntityDiscoveryConventionOptions> optionsAction = null)``` | Discovers entities from specified assemblies. *NB: each usage of method adds a new assembly scanning component, allowing to specify different rules for different assemblies.* |

The ```Discover(Action<EntityDiscoveryConventionOptions>)``` method further adds a convention which allows finding entities through criterias like which which base type to use, which namespace to include, etc.

### ```EntityDiscoveryConventionOptions``` methods

| Method | Description |
| ------ | ------------------------ |
| ```WithBaseType<T>(bool includeAbstract = false)``` | Specifies a base entity type criteria to look for. By default requires the entities not to be abstract. |
| ```FromAssemblyContaining<T>()``` | Adds an assembly containing the type T to scan entities for. |
| ```FromAssembly(Assembly)``` | Adds an as assembly to scan entities for. |
| ```FromAssemblyConvention(FluentModelBuilderOptions)``` | Uses the original ```FluentModelBuilderOptions``` to access sibling Assembly convention for shared assemblies with Override convention |

#### Usage

##### Adding single entities
__Through ```Entities(...)```__

```c#
fmbo.Entities(entities => {
  entities
    .Add<MyEntity>()
    .Add<MyOtherEntity>();
});
```

__Directly__
```c#
fmbo
  .AddEntity<MyEntity>()
  .AddEntity<MyOtherEntity>();
```


##### Adding and configuring entities

__Through ```Entities(...)```__
```c#
fmbo.Entities(entities => {
  entities
    .Add<MyEntity>(entity => entity.Ignore(property => property.NotMappedProperty))
    .Add<MyOtherEntity>(entity => entity.Ignore(property => property.AnotherNotMapperProperty));
});
```

__Directly__
```c#
fmbo
  .AddEntity<MyEntity>(entity => entity.Ignore(property => property.NotMappedProperty))
  .AddEntity<MyOtherEntity>(entity => entity.Ignore(property => property.AnotherNotMapperProperty));
```

##### Discoverying entities
```c#
fmbo
  .Discover(discover => // Automatically adds entities to model that:
    discover
      .FromAssemblyContaining<MyEntity>() // Are contained in Assembly that contains MyEntity
      .WithBaseType<EntityBase>() // Are non-abstract types that inherit from EntityBase
      .When(type => type.Namespace.EndsWith(".Domain")))); // Are only in Domain namespace
);
```