## FluentModelBuilder

The basics of FluentModelBuilder are meant to be as simple as possible - everything is configurable and replaceable, while providing fluent interface with extension methods. The general principle of light library design is a centerpoint: no component should be loaded unless specified.


Leaving the fluent syntax aside for a moment, the raw method for building the model is follows:

```c#
var options = new FluentModelBuilderOptions();
options.DiscoverEntities(...); // Start fluent syntax
var builder = new FluentModelBuilder(options);
var model = builder.Build();
```

The extension method ```DbContextOptionsBuilder.BuildModel(Action<FluentModelBuilderOptions> optionsAction);``` is provided as shorthand.