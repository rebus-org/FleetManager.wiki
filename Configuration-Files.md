Three configuration files are relevant, when we're talking about Fleet Manager:

1. [The installer's configuration file: `fminstaller.appsettings.json`](#1-the-installers-configuration-file)
1. [The FM CLI configuration file: `fm.appsettings.json`](#2-the-fm-cli-configuration-file)
1. [Fleet Manager's configuration file: `appsettings.json`](#3-fleet-managers-configuration-file)

We'll walk through them one by one here. 🙂

## 1. The installer's configuration file

When you have run the installer the first time with a command the required the presence of a license, the installer will have added the license document to its configuration file, which is residing just next to the installer:

```
/fm-installer.exe
/fminstaller.appsettings.json
```

Its contents look somewhat like this:
```json
{
  "license": {
    "Document": {
      "Id": "1111112222233333coffeebada551111",
      "Licensee": {
        "Name": "Your Comnay Name",
        "Vat": "CC3847892748392-343"
      },
      "IssuedOn": "20190523"
    },
    "Signature": "nv754m5840mvh5frfrg95049586949yh8954y8549j=="
  }
}
```

When the installer needs to download new Fleet Manager binaries, it will use the license to acquire a token, which it will then use to download the necessary files.

The installer will also automatically inject the license into Fleet Manager's configuration, when running the configuration wizard.

## 2. The FM CLI configuration file

When the installer wizard has configured a Fleet Manager installation, it will have injected appropriate settings into the CLI configuration file, which is residing in the `cli` subdirectory of your Fleet Manager installation:

```
/cli/fm.exe
/cli/fm.appsettings.json
```

The CLI configuration file has the following layout:
```json
{
  "environments": {
    "local": {
      "key": "eyJ0eXAiOiJKV1Q(long key)fiyvbyFw",
      "ui": "http://MHG-PC:11011/ui",
      "api": "http://MHG-PC:11011/api"
    }
  }
}
```

which means that this particular CLI is configured with knowledge of one single Fleet Manager installation, `local`, which it will try to reach using the configured URLs and access key.



## 3. Fleet Manager's configuration file

The configuration file is residing next to `FleetManager.WebApp.exe`, which is the main executable.

```
/FleetManager.WebApp.exe
/appsettings.json
/(...) 100s of other files
```

Here's an example, including comments:

```json
```