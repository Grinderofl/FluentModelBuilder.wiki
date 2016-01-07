### Can I use Identity with this?
FluentModelBuilder is fully compatible with Identity, no deviations are required from standard `services.AddEntityFramework().AddDbContext<YourIdentityContext>()`. 

Do note, that using IEntityTypeOverride<> to configure core properties such as Email, UserName, etc, requires you to specify the Scope of AutoModelBuilder by using 

````c#
From.AssemblyOf<T>().Scope(BuilderScope.PostModelCreating);
```
