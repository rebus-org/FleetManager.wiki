When you enable [the Fleet Manager plugin](/rebus-org/FleetManager/wiki/Concepts#plugin) in your Rebus instance(s), you have the additional option of enabling the use of Fleet Manager as the "timeout manager", i.e. the thing that stored messages to be delivered at a later time.

This is done by calling the additional `.Timeouts(t => t.StoreInFleetManager())` configuration extension like so:

```csharp
services.AddRebus(
    configure => configure
        .(...)
        .Options(o => o.EnableFleetManager(...))
        .Timeouts(t => t.StoreInFleetManager())
);
```

Even though some transports (like Azure ServiceBus, Amazon SQS, ...) have this capability natively, using Fleet Manager to store deferred messages has the added benefit that the messages become visible and can be inspected.

(more doco soon 😉)