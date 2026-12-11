# Configuring the Vault

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/1918697596/Configuring+the+Vault>

* * *

## Repositories and backups

This section explains how to configure the ImaArchive Master and Derivative repositories, including their backup locations. Use these steps when you need to move the repositories or backups to new disk locations.

### Repository overview

* **Master repository** — stores the original images. It must be large enough for the full image collection, with additional capacity for future growth.
* **Derivative repository** — stores derivative images and edited versions created from the originals. It is initially empty and grows only as images are edited, so it can usually be smaller than the Master repository.

### Backup overview

Each backup should be at least the same size as the repository it protects. To avoid a single point of failure, store backups on a different drive from the repository. Ideally, each repository and backup location should have its own dedicated disk.

Master and Derivative backups can share backup disks if required. For example, Master Backup One and Derivative Backup One can be stored on the same backup disk. A typical resilient setup therefore uses at least three disks: one for the repositories and two for backups, or more if each location is fully separated.

## Configure the repositories

Use the ImaArchive administration tool, `iaadmin.exe`, to view and update repository configuration.

* Use `iaadmin show` to verify current settings.
* Use `iaadmin config` to update repository and backup paths.

### Before you start

Open Command Prompt with administrator permissions:

1. Open the Windows Start menu.
2. Find **Command Prompt**.
3. Right-click it and select **Run as administrator**.

Run all commands from an elevated Command Prompt. Configuration changes may fail if the command prompt does not have administrator permissions.

### Check the current Master configuration

To view the current Master repository configuration, run:

```bash
iaadmin show --setting=master
```

Example output:

```bash
Master Archive

Master Archive Location
C:\ProgramData\IDK-Software\ImgArchive\master

Master Archive Backups
Backup One Enabled:        False
Path not Valid:            C:\ProgramData\IDK-Software\ImgArchive\backup\MasterBackup1
Backup Two Enabled:        False
Path not Valid:            C:\ProgramData\IDK-Software\ImgArchive\backup\MasterBackup2

0000:Success
```

This output shows that the Master repository path is `C:\ProgramData\IDK-Software\ImgArchive\master` and that both Master backups are disabled.

### Set the Master repository path

Use the `--folders` option to set the Master repository location.

Syntax:

```bash
iaadmin config --folders MasterPath=<path>
```

Example: to set the Master repository to `D:\Master`, run:

```bash
iaadmin config --folders MasterPath="D:\Master"
```

Verify the change:

```bash
iaadmin show --setting=master
```

### Set the Derivative repository path

Use the same process to set the Derivative repository location.

Syntax:

```bash
iaadmin config --folders DerivativePath=<path>
```

Example: to set the Derivative repository to `D:\Derivative`, run:

```bash
iaadmin config --folders DerivativePath="D:\Derivative"
```

Verify the change:

```bash
iaadmin show --setting=derivative
```

## Configure backups

Master and Derivative backups are configured in the same way, but use different command options.

* For Master backups, use:
    ```bash
    iaadmin config --master <Option=Value>
    ```
* For Derivative backups, use:
    ```bash
    iaadmin config --derivative <Option=Value>
    ```

Each backup has two settings:

* whether the backup is enabled or disabled
* the backup path

Both settings must be correct before the backup will work. The backup must be enabled, and the path must point to a valid location.

### Enable a backup

The following example enables Master Backup One.

```bash
iaadmin config --master BackupOneEnabled=Enabled
```

To enable other backups, use the same command pattern and change the repository type or backup option as required.

### Set a backup path

The following example sets the path for Master Backup One to `E:\MasterBackup1`.

Syntax:

```bash
iaadmin config --master BackupOne=<path>
```

Command:

```bash
iaadmin config --master BackupOne="E:\MasterBackup1"
```

This sets the Master Backup One path to `E:\MasterBackup1`. To configure other backups, use the same process and change the option name and path as required.

### Verify Derivative backup configuration

To check the Derivative repository and backup configuration, run:

```bash
iaadmin show --setting=derivative
```

Example output:

```bash
Derivative Archive

Derivative Archive Location
C:\ProgramData\IDK-Software\ImgArchive\derivative

Derivative Archive Backups
Backup One Enabled:        True
Path not Valid:            C:\temp\derivative\backup_1
Note: This is an error condition because the Derivative Backup One path is not valid.
Backup Two Enabled:        False
Path not Valid:            C:\ProgramData\IDK-Software\ImgArchive\backup\DerivativeBackup2

0000:Success
```

If a backup path is reported as `Path not Valid`, create the folder or update the configuration to point to a valid location before relying on that backup.