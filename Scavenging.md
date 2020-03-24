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

### Bus instances

Logs from individual bus instances ("bus started", "heartbeat", etc.) are deleted after one hour without any signs of activity from that instance.

Should a bus instance reappear after such a period of silence, it will reappear in the application, but Fleet Manager will not know when the bus started, changed its number of workers, etc.

### Account log

The log of activities within an account will be kept for one month, meaning that entries older than one month are periodically deleted.

### Histograms

Histograms keeping track of message activity per queue/machine/bus instance are deleted after 360 days of not having tracked any activity for that entity.