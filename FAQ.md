### Does FluentModelBuilder support Identity?
Identity is fully supported, no deviations are required from standard 
```c#
services.AddDbContext<YourIdentityContext>(x => x
    .Configure(c => c.Using()/*...*/));
services.AddIdentity().AddEntityFrameworkStores<YourIdentityContext>();
```

### Does FluentModelBuilder support Migrations?
Migrations are fully supported, as long as there's no non-standard deviations from application initialisation.

