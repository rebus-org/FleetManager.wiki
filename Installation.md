This guide is about doing an on-premise installation of Fleet Manager, i.e. how to install it on a machine in your own hosting center.

Fleet Manager comes in the form of a Windows Service with an embedded web server.

## Requirements

* Server with a minimum of 8 GB ram, preferably 16 GB.
* .NET runtime capable of running .NET 4.6.2 (will be a self-contained .NET Core app soon).
* Access to MongoDB server, possibly running locally (SQL Server will be available soon).
* Access to local file system.
* Message Queueing (MSMQ) enabled.

## Installation guide

You install Fleet Manager by getting a hold of the installer. It's a small WPF program that makes it easier to download, configure, and install the program.