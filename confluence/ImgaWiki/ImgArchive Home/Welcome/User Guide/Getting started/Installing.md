# Installing

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/1757052929/Installing>

* * *

# Installing ImgArchive

ImgArchive installs as a small set of Windows command-line tools. This page explains how to download and install the default package, verify the tools run correctly, check the default archive and workspace locations, and use a small set of Windows GUI applications that help configure and set up the installation.

## Overview

The main executables are:

* `iavault.exe` — the ImgArchive client tool used to operate ImgArchive from the command line.
* `iaadmin.exe` — the administration tool used for configuration and housekeeping tasks.
* `iarbk.exe` — supports remote and cloud backup processes.

Installation has two parts: first install ImgArchive with the default setup, then configure the runtime environment to match your requirements.

## Prerequisites

* Review the system requirements before installation to make sure your hardware and storage layout can support the archive you plan to create.
* Use a 64-bit Windows PC.
* Install the Microsoft Visual Studio 2022 redistributable packages if they are not already installed.
* Run ImgArchive in elevated mode where possible so the tools have full access to the machine.

## Downloading ImgArchive

Download the 64-bit installation package from [http://imgarchive.com/download](http://imgarchivevault.com/download). The download provides `iasetup.zip`, which contains the installer `iasetup.exe`. Extract the ZIP file, then double-click `iasetup.exe` to start the installer.

The installer is packaged as a ZIP file because some virus checkers block direct downloads of executable files. This early release is not yet registered with Microsoft. If Windows blocks the installer, update your app installation settings by going to `Settings` > `Apps` > `Advanced app settings`, then set **Choose where to get apps** to **Anywhere**.

## Microsoft redistributable packages

On Windows, ImgArchive uses the Microsoft Visual Studio 2022 redistributable packages. These packages must be installed before you use ImgArchive. They may already be present because many Windows applications depend on them. If you need to install them, download them from Microsoft:

[https://www.microsoft.com/en-gb/download/details.aspx?id=40784](https://www.microsoft.com/en-gb/download/details.aspx?id=40784)

An MSI installer, `iasetup.msi`, is planned. It will include all required packages and install the application in the default locations. Coming soon.

# Verify the default installation

ImgArchive installs command-line tools only. Open a new Command Prompt (`cmd.exe`) before running the verification commands below.

* `iavault.exe` — the ImgArchive client tool used to operate ImgArchive.
* `iaadmin.exe` — the ImgArchive administration tool used for configuration and housekeeping support.

### To run the ImgArchive client tool

```bash
C:\iavault.exe
```

If installed correctly you will see the following help message:

```bash
iavault - Image archive client provides the means to operate ImgArchive from the command line
```

### To run the ImgArchive administration tool

`c:\iaadmin.exe<cr>`

If installed correctly, you will see this help message:

`iaadmin Tool provides administration housekeeping support for ImgArchive.`

`usage: iaadmin subcommand [options] [args]`  
`ImgArchive command line administrator, version 1.0.0.1`  
`Type 'iaadmin help <subcommand>' for help on a specific subcommand.`  
`iaadmin is the primary command-line interface to administer ImgArchive.`

## Checking the installation

The iaadmin tool provides a show sub-command to display the current installation status. Use this command:

`C:\Users\iferg>iaadmin.exe show --setting=folders`

The output will be:

`Folders`

`ImaArchive Home Location`  
`IMGARCHIVE_HOME using System Environment at location:`  
`C:\ProgramData\IDK-Software\ImgArchive`

`Application paths`  
`Configuration path: C:\ProgramData\IDK-Software\ImgArchive/config`  
`System path: C:\ProgramData\IDK-Software\ImgArchive/system`  
`Log path: C:\ProgramData\IDK-Software\ImgArchive/logs`  
`Tools path: C:\ProgramData\IDK-Software\ImgArchive/tools`  
`Hook path: C:\ProgramData\IDK-Software\ImgArchive/hooks`  
`History path: C:\ProgramData\IDK-Software\ImgArchive/history`  
`SQL Database path: C:\ProgramData\IDK-Software\ImgArchive/sqldb`  
`Templates path: C:\ProgramData\IDK-Software\ImgArchive/templates`  
`Duplicates path: C:\ProgramData\IDK-Software\ImgArchive/dups`

This shows where ImgArchive is located.

To display the primary repositories' locations, use two other settings:

Type:

`C:\Users\iferg>iaadmin.exe show --setting=master`

to display the master repository settings. The output will be:

`Master Archive`

`Master Archive Location`  
`C:\ProgramData\IDK-Software\ImgArchive/master`

`Master Archive Backups`  
`Backup One Enabled: False`  
`Path not valid: C:\ProgramData\IDK-Software\ImgArchive/backup/MasterBackup1`  
`Backup Two Enabled: False`  
`Path not valid: C:\ProgramData\IDK-Software\ImgArchive/backup/MasterBackup2`

And type:

`C:\Users\iferg>iaadmin.exe show --setting=derivative`

to display the derivative repository settings. The output will be:

`Derivative Archive`

`Derivative Archive Location`  
`C:\ProgramData\IDK-Software\ImgArchive/derivative`

`Derivative Archive Backups`  
`Backup One Enabled: False`  
`Path not valid: C:\ProgramData\IDK-Software\ImgArchive/backup/DerivativeBackup1`  
`Backup Two Enabled: False`  
`Path not valid: C:\ProgramData\IDK-Software\ImgArchive/backup/DerivativeBackup2`

Another setting you may need is the location of the working folders: the Workspace, the picture catalogue, and the Web picture catalogue.

For this installation, we will check only the workspace location. Type:

`C:\Users\iferg>iaadmin.exe show --setting=workspace`

By default, the workspace automatically imports new images as read-only.  
To edit an image, check it out of the archive. See [http://imgawiki.org](http://imgawiki.org) for instructions.

`Workspace`

`Workspace Location`  
`C:\Users\<your name>\ImgArchive\Workspace`  
`Auto view: On`  
`Auto checkout: Off`

## Finally

To add images to the archive, import them by pointing iaarc.exe to the image location:

iaarc.exe import --source-path=<path to images to be imported>

For example:

`iaarc.exe import --source-path=C:\Pictures`

Here, C:\Pictures is the folder containing the images.

iaarc.exe will show the import status and finish with something like:

`[ SUMMARY ] Stage 4: Validating images completed`  
`[ SUMMARY ] Imported 4 image files found in 3 Folder(s) into the archive, 0 image files rejected`  
`[ SUMMARY ] Application completed successfully at Wed Oct 14 12:34:33 2020`

This means 4 image files were found and imported.

In the workspace, the 4 images will be under the date created or shot.

You may need to customise this default setup to optimise disk usage. See [Setting up](/wiki/spaces/ImgaWiki/pages/1756626949/Configuring+the+installation).