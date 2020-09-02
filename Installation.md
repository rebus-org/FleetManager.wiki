This guide is about doing an on-premise installation of Fleet Manager, i.e. how to install it on a machine in your own hosting center.

> ⚠ Please note that Fleet Manager versions up to and including 3 are based on .NET 4.6.2 and are installed in a different way than described here. Please see the [[Legacy Installation]] page for the instructions on how to maintain a legacy installation.

Fleet Manager comes in the form of a self-contained 64 bit Windows executable. It's based on ASP.NET Core, so its main executable is an .exe, which is also capable of being served from an IIS or as an Azure App Service application. Moreover, it has Windows Service integration and is self-installable via the command line.

## Requirements

* Server with a minimum of 8 GB ram, preferably 16 GB.
* Access to MongoDB server OR Microsoft SQL Server.
* Access to local file system.
* Message Queueing (MSMQ) enabled OR access to file system OR Azure Service Bus for messaging.

