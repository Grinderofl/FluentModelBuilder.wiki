### Does FluentModelBuilder support Identity?
Identity is fully supported, no deviations are required from standard 
```c#
services.AddEntityFramework().AddDbContext<YourIdentityContext>()
services.AddIdentity().AddEntityFrameworkStores<YourIdentityContext>();
services.ConfigureEntityFramework(...); // FluentModelBuilder
```
Do note, that using IEntityTypeOverride<> to configure core properties such as Email, UserName, etc, requires the scope to be set to `PostModelCreating`:

````c#
From.AssemblyOf<T>().Scope.PostModelCreating();
```

### Does FluentModelBuilder support Migrations?
Migrations are fully supported, as long as there's no non-standard deviations from application initialization.
