Fleet Manager is an operations tool tailored for Rebus-based systems.

It receives events from Rebus instances and thus know a lot about what's going on in your system.

Fleet Manager consists of:

* Plugin – NuGet package [Rebus.FleetManager](https://www.nuget.org/packages/Rebus.FleetManager), which must be enabled on all Rebus instances
* API – receives events from Rebus instances and saves them to an event store
* UI – backend processor that maintains read models as projections of the events

which pretty much looks like this:

![Fleet Manager overview](https://raw.githubusercontent.com/rebus-org/FleetManager/master/img/fleet-manager-overview.jpg)