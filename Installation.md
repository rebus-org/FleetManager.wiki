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

When you've unzipped it, open up a console in the directory it's in, e.g. `C:\apps\fminstaller`, and try invoking it with the `fm-installer`
```dos
C:\apps\fminstaller> fm-installer
```
which should yield an output similar to this:
```dos
   __ _         _
  / _| |___ ___| |_ _ __  __ _ _ _  __ _ __ _ ___ _ _
 |  _| / -_) -_)  _| '  \/ _` | ' \/ _` / _` / -_) '_|
 |_| |_\___\___|\__|_|_|_\__,_|_||_\__,_\__, \___|_|
   INSTALLER                            |___/

Please invoke with a command - the following commands are available:

    Service:

      install - Registers Fleet Manager with Windows Service Control
      uninstall - Unregisters Fleet Manager from Windows Service Control

    Installation:

      extract - Extracts Fleet Manager binaries into the specified path
      list - Lists available Fleet Manager binaries
      update - Updates an already-existing Fleet Manager installation

    Configuration:

      wizard - Starts the configuration wizard

Invoke with -help <command> to get help for each command.

Exit code: -1
```

Now you're ALMOST ready to start installing Fleet Manager, you only need to configure it with the license provided to you by Rebus FM. It will ask you for this the first time you run a command that requires it, so let's just do that now by trying to list all of the Fleet Manager binaries available to us:

```dos
> fm-installer list
```
should result in output similar to this:
```dos
   __ _         _
  / _| |___ ___| |_ _ __  __ _ _ _  __ _ __ _ ___ _ _
 |  _| / -_) -_)  _| '  \/ _` | ' \/ _` / _` / -_) '_|
 |_| |_\___\___|\__|_|_|_\__,_|_||_\__,_\__, \___|_|
   INSTALLER                            |___/

A configuration file could not be found at the following path:

    C:\apps\fminstaller\fminstaller.appsettings.json

You will need a configuration file with a valid Fleet Manager license document to run this.

Would you like to create a configuration file now? (y/n)
```

Please press Y and then copy/paste the single-line license string in. When you've done that, try
```dos
> fm-installer list
```
again – this time, the output should be similar to this:
```dos
   __ _         _
  / _| |___ ___| |_ _ __  __ _ _ _  __ _ __ _ ___ _ _
 |  _| / -_) -_)  _| '  \/ _` | ' \/ _` / _` / -_) '_|
 |_| |_\___\___|\__|_|_|_\__,_|_||_\__,_\__, \___|_|
   INSTALLER                            |___/

Loading list of remote binaries...
+---------------+---------+----------+----------+---------+
| Name          | Version | Size     | IsRemote | IsLocal |
+---------------+---------+----------+----------+---------+
| fm-4.0.27.zip | 4.0.27  | 84,81 MB | X        |         |
| fm-4.0.26.zip | 4.0.26  | 84,81 MB | X        | X       |
| fm-4.0.25.zip | 4.0.25  | 84,81 MB | X        | X       |
| fm-4.0.24.zip | 4.0.24  | 84,81 MB | X        |         |
| fm-4.0.23.zip | 4.0.23  | 84,81 MB | X        | X       |
+---------------+---------+----------+----------+---------+

(search returned 17 results - only showing the newest 5)
```
which means that you're good to go 🙂

### 2. Use installer CLI to download the most recent Fleet Manager binaries



### 3. Use installer CLI to extract the downloaded binary to a location on your machine



### 4. Use installer CLI to configure your local installation



### 5. Use installer CLI to register it as a Windows Service
