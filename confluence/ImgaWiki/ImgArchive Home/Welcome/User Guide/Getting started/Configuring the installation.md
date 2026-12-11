# Configuring the installation

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/1756626949/Configuring+the+installation>

* * *

ImgArchive offers flexible installation methods to maximise available hardware. It provides various configuration options to achieve this flexibility. This section explains these options and their optimal use.

Configuring the installation involves adapting the standard setup to meet your requirements.

The following areas may require configuration changes:

1. General settings such as logging level.
2. The Vault.
3. The user space.
4. Import workflow configuration.

The following sections detail these steps.

## General configuration

## Configuring the Vault

The vault contains two repositories: the Master and Derivatives. These are the main focus of vault configuration.

## Configuring the user space

The user space provides a safe location for files that are being prepared before they are committed to the Vault. It may contain imported source material awaiting processing, staging folders created during the import workflow, generated working copies, cache or temporary files, and user-specific log files where configured.

Use the user space for active work only. Do not treat it as the authoritative archive location. Once files are accepted into ImgArchive, the Vault Master and Derivatives repositories are responsible for managed archive storage.

### Default location

On Windows, the default user space location is:

```bash
C:\Users\<Your User Name>\ImgArchive
```

A typical user space may include folders or files for:

* Import staging and processing queues.
* Temporary files created while images are checked, transformed or indexed.
* Working copies used during review or correction.
* Cache data that can be recreated by the application.
* Diagnostic logs, if logging is configured to write there.

### When to move the user space

Move the user space when the default location on drive C: does not meet operational needs. Common reasons include:

* **Space constraints:** large imports can consume significant temporary storage before files are committed to the Vault.
* **Performance:** placing active working files on a fast SSD can improve import and processing speed.
* **Disk layout:** storing temporary work on a separate disk can reduce contention with the operating system and application binaries.
* **SSD versus HDD planning:** use SSD storage for active processing where performance matters, and HDD storage where capacity is more important.
* **Multi-user machines:** each user should normally have a separate user space to avoid file ownership and workflow conflicts.

### How to change the location

Change the user space by updating the ImgArchive configuration rather than moving folders manually after the application has started using them. The configuration files are held under the system configuration folder:

```bash
C:\ProgramData\IDK Software\ImgArchive
```

The exact file and setting name depend on the installed version and deployment model. As an example only, a setting might be named `UserSpacePath` and point to a directory such as `D:\ImgArchive\UserSpace\Iain`. Use the configuration template or administrator guidance supplied with your installation, and ensure the target folder exists before restarting ImgArchive.

After changing the configuration, restart ImgArchive and confirm that new import staging and working files are created in the new location. If existing in-progress work must be retained, copy it to the new location before restarting and verify access permissions.

### Permissions and security

Apply NTFS permissions that match the intended usage:

* For a per-user user space, grant full control to the Windows user who runs ImgArchive and to administrators only.
* For a shared location, grant access only to the users or service accounts that require it, and avoid broad permissions such as Everyone full control.
* Use least privilege: users need to create, modify and delete working files, but unrelated users should not be able to read or alter another user’s workspace.
* Ensure antivirus, endpoint protection and backup tools do not lock temporary files during active imports.

### Backup considerations

The user space is normally not the primary backup target. Vault backups should protect the Master and Derivatives repositories because they contain the managed archive content.

Back up the user space only if it contains unfinished import work that cannot be recreated. Exclude cache, temporary and staging folders where possible to avoid large, low-value backups. If user-space logs are required for audit or support purposes, back up the relevant log folder according to your retention policy.

### Troubleshooting checklist

If the user space is misconfigured, ImgArchive may fail to start, imports may stop part-way through, or temporary files may appear in the wrong location. Check the following:

* Confirm the configured path exists and is spelled correctly.
* Check that the Windows user running ImgArchive has read, write, create and delete permissions.
* Verify that the path is not inside the Vault Master or Derivatives repositories.
* Ensure the disk has enough free space for the largest expected import batch.
* Check that the drive is online and available before ImgArchive starts, especially for removable, mapped or network storage.
* Review ImgArchive logs for access denied, path not found or disk full messages.
* If imports are slow, compare performance between the current location and a faster local SSD.
* After fixing the configuration, restart ImgArchive and run a small test import before resuming production work.

## Configuring the import workflow

ImgArchive installs by default in three locations on the home disk, usually drive C:. These are:

* Binary folder - C:\Program Files\IDK Software\ImgArchive
* Configuration folder - C:\ProgramData\IDK Software\ImgArchive
* Working area folder - C:\Users\<Your User Name>\ImgArchive

These folders contain the following:

* **Binary folder** - contains the ImgArchive binaries.
* **Configuration folder -** contains the configuration, including default files.
* **Working area folder -** used by the user to store working image files.

These folders may need optimisation to maximise drive usage. The default locations use only the home disk drive C:, which is likely insufficient for the Image archive. Backup areas are disabled in the default installation.