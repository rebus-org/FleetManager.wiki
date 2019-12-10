This feature enables archival of all messages that

* are successfully handled by a Rebus instance, or
* are published by a Rebus instance(*)

## Configuration

It must be enabled on a per-Rebus-instance basis like this:
```csharp
Configure.With(...)
    .(...)
    .Options(o => {
        var settings = new FleetManagerSettings(
            messageAuditingLevel: MessageAuditingLevel.Full
        );

        o.EnableFleetManager(..., settings);
    })
    .Start();
```
where `MessageAuditingLevel.Full` is the setting to make note of, as it defaults to `MessageAuditingLevel.Meta`, which does NOT include message payloads.

## Data ingestion

Once one or more connected Rebus instances have their message auditing level set to FULL, they will start forwarding message payloads to Fleet Manager.

**Warning:** Increasing the level will increase the amount of data ingested by Fleet Manager, leading to a quicker usage of the quota – please watch the quota after you enable this feature and get in touch if you need an increase.

## Inspecting the archive

Once every night, all audited messages are collected into a [GZIP](https://www.gzip.org/)ped [JSONL](http://jsonlines.org/) file, which can be found in Fleet Manager under Messages/Auditing.

---
(*) The reason that published messages are archived too, is because there could be 0 subscribers, in which case all traces of that particular message would be lost.

Archiving both all published and handled messages ensures that we get at least one copy of each message, but in many cases we get more.