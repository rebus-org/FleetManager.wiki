Here's an example of a Docker Compose file for Fleet Manager. 🐳 

It assumes that it has access to external MongoDB on `mongodb://your-mongo-host` and external Kafka on `tcp://your-kafka-host`, but these connections may be set to other types of connection strings to use other types of persistence, and the configured types of persistence may of course also be included as services in the file as well, if you like.

```yaml
version: "3"

services:
  fleetmanager:
    image: "mookid8000/fleetmanager:4.28.6"
    restart: "unless-stopped"
    ports: 
      - "5000:5000" 
    volumes:
      - servicebus_directory:/usr/share/servicebus
    logging:
      driver: "json-file"
      options:
        max-size: "50m"
    environment:
      # Listen URL - should correspond to mapped port above
      FM_APPSETTINGS__LISTENURL: "http://+:5000"

      # Add license details here
      FM_APPSETTINGS__LICENSE__DOCUMENT__ID: "473897a34bb2233de3f56cb53e6ab563"
      FM_APPSETTINGS__LICENSE__DOCUMENT__ISSUEDON: "20220907"
      FM_APPSETTINGS__LICENSE__DOCUMENT__LICENSEE__NAME: "Your Company Name"
      FM_APPSETTINGS__LICENSE__DOCUMENT__LICENSEE__VAT: "XX33478473.43874"
      FM_APPSETTINGS__LICENSE__SIGNATURE: "gjg48gj434j7j49j7g8j678954j7grjig498484u5f=="

      # Configuration
      ## Master key which will be used to generate all kinds of tokens - keep secret!
      FM_APPSETTINGS__MASTERKEY: "GHUGEIWhukgeusgelksGHUKELHGKELSHUKLgehsuklgesHGUKELHUKGLEWghueghkelw="

      ## Configures the URL Fleet Manager should advertise to the outside world
      FM_APPSETTINGS__URL: "http://localhostname:5000"

      ## Configures the API URL Fleet Manager should advertise to the outside world (i.e. the)
      FM_APPSETTINGS__APIURL: "http://localhostname:5000/api"

      ## Configures events database - can be hostname+port (Kafka assumed) or a local directory (embedded events db)      
      FM_CONNECTIONSTRINGS__EVENTS: "your-kafka-host:9092"

      ## Configures other types of storage - master data (can be MongoDB or SQL Server)
      FM_CONNECTIONSTRINGS__MASTER: "mongodb://your-mongo-host:27017/fm-prod-master?maxIdleTimeMS=60000&maxPoolSize=1000"
      ## Primary projections (can be MongoDB or local directory)
      FM_CONNECTIONSTRINGS__VIEWS: "mongodb://your-mongo-host:27017/fm-prod-views?maxIdleTimeMS=60000&maxPoolSize=1000"
      ## Secondary projections (can be Azure Storage, directory path, MongoDB, or Amazon S3)
      FM_CONNECTIONSTRINGS__VIEWBLOBS: "mongodb://your-mongo-host:27017/fm-prod-blobs?maxIdleTimeMS=60000&maxPoolSize=100"
      ## Commands from FM to Rebus instances (can be MongoDB, SQL Server, or local directory)
      FM_CONNECTIONSTRINGS__COMMANDS: "mongodb://your-mongo-host:27017/fm-prod-commands?maxIdleTimeMS=60000&maxPoolSize=500"
      ## Data bus (can be Azure Storage, directory path, MongoDB, or Amazon S3)
      FM_CONNECTIONSTRINGS__DATABUS: "mongodb://your-mongo-host:27017/fm-prod-blobs?maxIdleTimeMS=60000&maxPoolSize=100"
      ## Message bus (can be Azure Service Bus, Amazon SQS, or directory path)
      FM_CONNECTIONSTRINGS__SERVICEBUS: "/usr/share/servicebus"

      ## Configures the topic to use for event streaming (mostly relevant if the 'events' connection string is Kafka)
      FM_APPSETTINGS__KAFKATOPIC: "fm-events-1"

      ## Override PRODUCER (not consumer) topic - can be used to migrate to a new topic, e.g. when changing number of partitions
      #FM_APPSETTINGS__KAFKATOPICPRODUCEROVERRIDE: "fm-events-1"

      ## Defines how often the view blobs repository should be crawled for expired blobs
      FM_APPSETTINGS__CLEANUPEXPIREDVIEWBLOBSINTERVAL: "01:00:00"

      ## Set to a valid email address to send ERROR logs to an email address
      FM_APPSETTINGS__LOGERRORMAILS: ""

      ## Set to a valid file path pattern (e.g. /var/logs/fm/log.txt) to write logs to rolling files
      FM_APPSETTINGS__LOGPATH: ""

      ## Configure SMTP settings to FM can send emails (or set the host to a local email pickup directory)
      FM_APPSETTINGS__SMTP__HOST: "your.smtp.server.com"
      FM_APPSETTINGS__SMTP__PORT: "587"
      FM_APPSETTINGS__SMTP__USER: "some-user-name"
      FM_APPSETTINGS__SMTP__PASS: "your-smtp-password"

volumes:
  servicebus_directory:


```