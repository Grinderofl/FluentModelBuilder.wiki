## Entities

Entities are a central part of any Model. As they are added via a convention, it's easiest accessed via an extension method ```FluentModelBuilderOptions.Entities(...)```

#### ```Entities(entities => ...``` methods

| Method | Description |
| ------ | ---------------------- |
| ```Add<T>()``` | Adds single entity of type T to model |
| ```Add<T>(Action<EntityTypeBuilder<T>> builderAction = null)``` | Adds single entity of type T to model and configures it |
| ```Discover(Action<EntityDiscoveryConventionOptions> optionsAction = null)``` | Discovers entities from specified assemblies |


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