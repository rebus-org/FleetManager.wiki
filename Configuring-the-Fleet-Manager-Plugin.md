When you connect a Rebus instance to Fleet Manager, you will be calling `.EnableFleetManager(...)` in the options configurer, like so:
```csharp
Configure.With(...)
	.(...)
	.Options(o => o.EnableFleetManager(...))
	.Start();
```
The first two arguments to the configuration extension method are

1. The URL of the Fleet Manager instance you want to connect to, and
1. The API key you want to use

so making the call will usually look something like this:
```csharp
Configure.With(...)
	.(...)
	.Options(o => o.EnableFleetManager(url, key))
	.Start();
```

If you're using the cloud-hosted Fleet manager, the URL will be `https://api.rebus.fm`. If you're using an on-premise installation, it will be something else.

The API key will be something you go and generate in Fleet Manager under the relevant account. It both authenticates and authorizes the Rebus instance to record events in Fleet Manager, and it decides which account the events go into. Therefore, it's totally OK to share the API key among multiple Rebus instances, as long as you want them to show up under the same account.

## More configuration options

In addition to the aforementioned two arguments, a third argument can specify some `FleetManagerSettings` to use:
```csharp
var settings = new FleetManagerSettings();

Configure.With(...)
	.(...)
	.Options(o => o.EnableFleetManager(url, key, settings))
	.Start();
```

The constructor of `FleetManagerSettings` has default parameters for all of the defaults, and you may then set any of them if you like. The following parameters are available:

