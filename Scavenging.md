As Fleet Manager avoids *deleting* data in most cases (e.g. when you hide queues/machines, archive failed messages, etc), Fleet Manager will periodically reclaim storage space by scavenging various areas of the application in the background.

## Alerts

Alerts are not deleted for now. They probably will be in the future.

## Projections

### Queues

Queues hidden from the application are deleted after having stayed hidden for one month.

### Machines

Machines hidden from the application are deleted after having stayed hidden for one month.

### Failed Messages

Failed messages moved to the archive are deleted after having stayed there for one month.