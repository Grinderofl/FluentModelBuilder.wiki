Sometimes one can use multiple context types in one application. FluentModelBuilder has full support for configuring a selector for which DbContext to apply its configuration to.

To specify the context selector, there are two methods:
#### Method 1 - Generics
Specify the DbContext type with `Context<TContext>()` method
```c#
From.AssemblyOf<T>().Context<MyDbContext>();
```

#### Method 2 - Lambda expression
Specify the selector via a `Func<DbContext,bool>` 
```c#
From.AssemblyOf<T>().Context(dbContext => typeof(MyDbContext).IsAssignableFrom(dbContext.GetType()));
```
Lambda expressions can be used with generic definition, too, for example when you need to only apply it to a DbContext where change tracking is enabled...

