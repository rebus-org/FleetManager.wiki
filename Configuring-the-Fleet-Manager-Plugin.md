When you connect a Rebus instance to Fleet Manager, you will be calling `.EnableFleetManager(...)` in the options configurer, like so:
```csharp
Configure.With(...)
	.(...)
	.Options(o => o.EnableFleetManager(...))
	.Start();
```