When you enable [the Fleet Manager plugin](/rebus-org/FleetManager/wiki/Concepts#plugin) in your Rebus instance(s), it will install itself as the default way of handling failed messages.

This means that your ordinary dead-letter queues (named "error" by default) will no longer be used.

While this is the default behavior, it's possible to customize this by setting another dead-lettering strategy in the settings passed to the plugin:
```csharp
var settings = new FleetManagerSettings(deadLetteringStrategy: DeadLetteringStrategy.StoreInFleetManager);

Configure.With(...)
    .(...)
    .Options(o => o.EnableFleetManager(..., settings))
    .Start();
```
where `DeadLetteringStrategy` can be one of the following:

* `StoreInFleetManager` (default): Means that failed messages are stored in Fleet Manager
* `StoreInErrorQueue`: Failed messages are stored in an ordinary message queue (this is the default when not using the plugin)
* `StoreInFleetManagerAndErrorQueue`: Combination of the two options above, meaning that a failed message can be found in both places

## Delivery attempts

Your normal delivery attempts will be executed as you're used to – the plugin only replaces what happens AFTER all delivery attempts are executed (possibly including 2nd level retries), and Rebus decides that the message is poisonous.

## Delivery guarantee

The poison message will be stored _synchronously_ in Fleet Manager upon receiving it, so it's subject to your normal _at-least-once_ semantics. Fleet Manager then does deduplication by the source queue name and message ID, so it's guaranteed to be processed exactly once.

## See failed messages

Once one or more messages have been dead-lettered, a little red bubble will show next to the letter icon in the sidebar.

![](https://raw.githubusercontent.com/rebus-org/FleetManager/master/img/failed-messages/sidebar-1.png)

Switching to the letter tab will reveal a menu item called "Failed Messages"

![](https://raw.githubusercontent.com/rebus-org/FleetManager/master/img/failed-messages/sidebar-2.png)

next to which is a number, which is the number of poison messages currently active.

When you navigate to the Failed Messages page, you will see a list of all currently active poison messages.

![](https://raw.githubusercontent.com/rebus-org/FleetManager/master/img/failed-messages/listview.png)

## Poison message details

If you click on a message ID, a modal window will open up and show you the contents of the message (provided that it can be decoded by Fleet Manager<sup>1</sup>)

![](https://raw.githubusercontent.com/rebus-org/FleetManager/master/img/failed-messages/message-details-1.png)

In case you're curious, you can inspect the headers

![](https://raw.githubusercontent.com/rebus-org/FleetManager/master/img/failed-messages/message-details-2.png)

and see the entire captured details about the exception (which is an `AggregateException` consisting of all exceptions captured from each delivery attempt)

![](https://raw.githubusercontent.com/rebus-org/FleetManager/master/img/failed-messages/message-details-3.png)

Hopefully this will give you enough information to diagnose what went wrong, check that the error has gone away or deploy a cure, and then use Fleet Manager to deliver the failed messages back to their source queues.

---
1. Only unencrypted messages with a JSON or XML payload (correctly declared by `rbs2-content-type` header) can be decoded. Other payloads will not show up.