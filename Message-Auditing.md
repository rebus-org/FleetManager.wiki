This feature enables archival of all messages that are successfully handled by a Rebus instance.

## Configuration

It must be enabled on a per-Rebus-instance basis like this:

```csharp
services.AddRebus(
    configure => configure
        .(...)
        .Options(o => {
            var settings = new FleetManagerSettings(
                messageAuditingLevel: MessageAuditingLevel.Full
            );

            o.EnableFleetManager(..., settings);
        })
);
```

where `MessageAuditingLevel.Full` is the setting to make note of, as it defaults to `MessageAuditingLevel.Meta`, which does NOT include message payloads.

Setting the auditing level to `MessageAuditingLevel.Meta` simply means that Fleet Manager gets to record the headers of all successfully handled messages, which it can use to construct a sequence diagram to show on a failed message.

## Data ingestion

Once one or more connected Rebus instances have their message auditing level set to FULL, they will start forwarding message payloads to Fleet Manager.

**Warning:** Increasing the level will increase the amount of data ingested by Fleet Manager, leading to a quicker usage of the quota – please watch the quota after you enable this feature and get in touch if you need an increase.

## Inspecting the archive

Once every night, all audited messages are collected into a [GZIP](https://www.gzip.org/)ped [JSONL](http://jsonlines.org/) file, which can be found in Fleet Manager under Messages/Auditing.

