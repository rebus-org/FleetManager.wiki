This guide is about doing an on-premise installation of Fleet Manager, i.e. how to install it on a machine in your own hosting center.

> ⚠ Please note that Fleet Manager versions up to and including 3 are based on .NET 4.6.2 and are installed in a different way than described here. Please see the [[Legacy Installation]] page for the instructions on how to maintain a legacy installation.

Fleet Manager comes in the form of a self-contained 64 bit Windows executable OR a Linux (Debian)-based Docker image. It's based on modern .NET, so its main executable is an executable file, which is also capable of being served from an IIS or as an Azure App Service application, if you're on a Windows platform. Moreover, it has Windows Service integration and is self-installable via the command line.

## Here's how to install it on Linux 🐧

Host a container based on the Docker image from DockerHub (tag: `mookid8000/fleetmanager`) however you like to host your containers. And then check out [the configuration page about how to configure it with environment variables](https://github.com/rebus-org/FleetManager/wiki/Configuration#4-configuring-fleet-manager-with-environment-variables) on how to configure it.

You can see here how a Fleet Manager Docker Compose file could look: [[Docker Compose file example]]

## Here's how to install it on Windows 🪟

1. [Download the installer CLI](#1-download-the-installer-cli)
1. [Use installer CLI to extract the downloaded binary to a location on your machine](#2-use-installer-cli-to-extract-the-downloaded-binary-to-a-location-on-your-machine)
1. [Use installer CLI to configure your local installation](#3-use-installer-cli-to-configure-your-local-installation)
1. [Use installer CLI to register it as a Windows Service](#4-use-installer-cli-to-register-it-as-a-windows-service)

On this page, we'll go through the steps in greater detail... but first, a few words about the

### Requirements

* Server with a minimum of 8 GB ram, preferably 16 GB.
* Access to MongoDB server OR Microsoft SQL Server.
* Access to local file system OR Azure Storage Account OR Amazon S3 Bucket.
* Message Queueing (MSMQ) enabled OR access to file system OR Azure Service Bus OR Amazon SQS for messaging.

That wasn't too bad... now, let's go through the steps one at a time:

### Installation process

This guide describes how to initially download and install Fleet Manager. If you're looking for instructions on how to update an existing installations, please check out the page [[Updating an existing installation]].

Here goes – first, you'll need to

#### 1. Download the installer CLI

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




#### 2. Use installer CLI to extract the downloaded binary to a location on your machine

Open up a console in the directory where you've unzipped the Fleet Manager installer and use the `list` command to list all of the available binaries:
```dos
> fm-installer.exe list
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

As you might have guessed by now from the Xs in the `IsRemote`/`IsLocal` columns, a Fleet Manager binary can be available in a remote repository, and it can be made available in the installer's local cache.

Let's just go ahead and install the most recent binary into a suitable location on the hard drive, e.g. `C:\apps\fleetmanager` – we do that with the `extract` command – but first, let's try executing the command without any arguments:
```dos
> fm-installer extract
   __ _         _
  / _| |___ ___| |_ _ __  __ _ _ _  __ _ __ _ ___ _ _
 |  _| / -_) -_)  _| '  \/ _` | ' \/ _` / _` / -_) '_|
 |_| |_\___\___|\__|_|_|_\__,_|_||_\__,_\__, \___|_|
   INSTALLER                            |___/

The following required parameters are missing:

    -fmpath - Specifies which path to install to. Please point to an empty or a non-existent directory. (ENV)

The following optional parameters are also available:

    -version - Explicitly specifies which version to install. Default is to install the latest.

Invoke with -help <command> to get help for each command.

Exit code: -1
```

As you can see above, the command expects the `fmpath` parameter to be set, and it also supports an optional `version` parameter, which may be used if you're interested in explicitly picking out a version to extract.

> ❗ Look carefully at the CLI output above – see the `(ENV)` string next to the `fmpath` parameter documentation? It means that the installer _can automatically pick up the value from the environment_, so if you `set fmpath=<some-path>`, then it will use that automatically throughout all commands that accept the parameter!
>
> We are going to use that from now on, so please `set fmpath=C:\apps\fleetmanager` (or wherever you intend to install it). Don't worry, when you `set <parameter>=<value>`, the value is not stored anywhere, it's just added to the environment of the console window you're currently in.

So, let's set the variable and use the `extract` command:

```dos
> set fmpath=C:\apps\fleetmanager

> fm-installer extract
```
On my machine, it looked like this:
```dos
  __ _         _
  / _| |___ ___| |_ _ __  __ _ _ _  __ _ __ _ ___ _ _
 |  _| / -_) -_)  _| '  \/ _` | ' \/ _` / _` / -_) '_|
 |_| |_\___\___|\__|_|_|_\__,_|_||_\__,_\__, \___|_|
   INSTALLER                            |___/

Loading list of remote binaries...
Creating directory C:\apps\fleetmanager
Extracting Fleet Manager 4.0.27 into C:\apps\fleetmanager
Downloading fm-4.0.27.zip (84,81 MB)...   100 %
Unzipping fm-4.0.27.zip into C:\apps\fleetmanager...   100 %
Binary successfully extracted
Would you like to run the configuration wizard? (y/n)
```

If you read through the console output above, you can see that the binaries were already extracted into `C:\apps\fleetmanager`, and now the installer is offering to start the configuration wizard.

We COULD accept that by pressing Y, but let's just press N for now and execute the wizard in a separate step.




#### 3. Use installer CLI to configure your local installation

First, ensure that the `fmpath` variable points to the Fleet Manager installation you wish to configure (e.g. `C:\apps\fleetmanager`):
```dos
> set fmpath=C:\apps\fleetmanager
```

Now, let's start the configuration wizard:
```dos
> fm-installer wizard
```

The wizard will guide you though a bunch of steps, where you select various options and configuration values.

The result of this process is simply that these two files are created/updated:

1. `/appsettings.json`
1. `/cli/fm.appsettings.json`

(both relative to the root of the selected installation directory, e.g. `C:\apps\fleetmanager`).

In most cases, it will help you configure all of the necessary settings. After having done that, please open up both of the files in a text editor and inspect them to verify that the configuration values are correct.

You can read more about the configuration files on the page about [[Configuration Files]]


#### 4. Use installer CLI to register it as a Windows Service

When you are fairly certain that you've configured everything correctly, you can register Fleet Manager as a Windows Service by using the installer.

> ⚠ An elevated command prompt is required to do this, as it will register Fleet Manager in Windows Service Control.

First, ensure that the `fmpath` environment variable is pointing to your Fleet Manager installation
```dos
> set fmpath=C:\apps\fleetmanager
```

and then use the `install` command like this:

```dos
> fm-installer.exe install
   __ _         _
  / _| |___ ___| |_ _ __  __ _ _ _  __ _ __ _ ___ _ _
 |  _| / -_) -_)  _| '  \/ _` | ' \/ _` / _` / -_) '_|
 |_| |_\___\___|\__|_|_|_\__,_|_||_\__,_\__, \___|_|
   INSTALLER                            |___/

Running

    C:\apps\fleetmanager\FleetManager.WebApp.exe install

 /Registering Windows Service 'FleetManager' with binPath=C:\apps\fleetmanager\FleetManager.WebApp.exe
[SC] CreateService SUCCESS
```

If you want to remove it again, simply use the `uninstall` command:

```dos
> fm-installer.exe uninstall
   __ _         _
  / _| |___ ___| |_ _ __  __ _ _ _  __ _ __ _ ___ _ _
 |  _| / -_) -_)  _| '  \/ _` | ' \/ _` / _` / -_) '_|
 |_| |_\___\___|\__|_|_|_\__,_|_||_\__,_\__, \___|_|
   INSTALLER                            |___/

Running

    C:\apps\fleetmanager\FleetManager.WebApp.exe uninstall

 \Unregistering Windows Service 'FleetManager'
[SC] DeleteService SUCCESS
```

and that's basically it! 🙂