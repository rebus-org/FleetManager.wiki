This guide is about doing an on-premise installation of Fleet Manager, i.e. how to install it on a machine in your own hosting center.

> ⚠ Please note that Fleet Manager versions up to and including 3 are based on .NET 4.6.2 and are installed in a different way than described here. Please see the [[Legacy Installation]] page for the instructions on how to maintain a legacy installation.

Fleet Manager comes in the form of a self-contained 64 bit Windows executable. It's based on ASP.NET Core, so its main executable is an .exe, which is also capable of being served from an IIS or as an Azure App Service application. Moreover, it has Windows Service integration and is self-installable via the command line.

Here's how to install it:

1. [Download the installer CLI](#1-download-the-installer-cli)
1. [Use installer CLI to download the most recent Fleet Manager binaries](#2-use-installer-cli-to-download-the-most-recent-fleet-manager-binaries)
1. [Use installer CLI to extract the downloaded binary to a location on your machine](#3-use-installer-cli-to-extract-the-downloaded-binary-to-a-location-on-your-machine)
1. [Use installer CLI to configure your local installation](#4-use-installer-cli-to-configure-your-local-installation)
1. [Use installer CLI to register it as a Windows Service](#5-use-installer-cli-to-register-it-as-a-windows-service)

On this page, we'll go through the steps in greater detail... but first, a few words about the

## Requirements

* Server with a minimum of 8 GB ram, preferably 16 GB.
* Access to MongoDB server OR Microsoft SQL Server.
* Access to local file system.
* Message Queueing (MSMQ) enabled OR access to file system OR Azure Service Bus for messaging.

That wasn't too bad... now, let's go through the steps one at a time:

## Installation process

This guide describes how to initially download and install Fleet Manager. If you're looking for instructions on how to update an existing installations, please check out the page [[Updating an existing installation]].

Here goes – first, you'll need to

### 1. Download the installer CLI

Here's a link to the installers: https://github.com/rebus-org/FleetManager/tree/master/installers – download the most recent one, and unzip it to a location on the machine you intend to install Fleet Manager on.



### 2. Use installer CLI to download the most recent Fleet Manager binaries



### 3. Use installer CLI to extract the downloaded binary to a location on your machine



### 4. Use installer CLI to configure your local installation



### 5. Use installer CLI to register it as a Windows Service
