# What is ImgArchive

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/799375952/What+is+ImgArchive>

* * *

# ImgArchive overview

Digital images can be created in seconds and lost just as fast. Digital files allow exact copies. ImgArchive protects original images, creates managed versions during editing, and stores copies on various media and locations, including cloud storage.

ImgArchive safeguards a digital image archive by controlling image movement between a protected Vault, user workspaces, and backup locations.

At a high level, ImgArchive has two main areas:

1. **Digital Vault:** the protected, organised store for original images, edited versions, and backups.
2. **User Space:** the workspace where users view, edit, export, and validate image copies without altering the protected originals.

## The Digital Vault

The Digital Vault is the secure source of truth for the archive. It stores original images, edited versions, and backups in a logical structure, making images easy to find and protect.

The Vault uses a copy-only model. Originals and stored versions remain inside; ImgArchive copies them out for viewing, editing, or export. These copies typically go to User Space.

This applies to edited images too. When a copy is edited and returned, ImgArchive stores it as a new version and marks it current without overwriting the original. The full version history remains intact.

This enables a flexible, non-destructive workflow for editing and managing images.

The Vault manages two backup types: online backups for quick recovery and offline backups for remote or cloud protection.

### On-line Backups

Online backups protect originals and all stored versions. If master images are damaged, these backups repair the Vault. ImgArchive supports two online backups.

### Off-line Backups

Offline backups add remote or cloud protection. ImgArchive supports three offline backups and uses _**rclone**_ to integrate with remote storage.

## The User space

User Space is where images are made available to you for viewing, editing, and export. It is less controlled than the Vault, so files can be deleted or damaged. ImgArchive can validate User Space and quickly repair it by copying clean images back from the Vault.

User Space is divided into two areas: Workspace and Pictures space.

**Workspace:** the controlled working area for checking images out of the Vault, editing them safely, and checking completed work back in as managed new versions. A check-out copies the selected image version from the protected Vault into the Workspace and marks it as the active working copy. The Vault version remains unchanged and protected while the Workspace copy is edited.

While an image is checked out, ImgArchive can treat it as locked for editing so that competing changes are avoided. Users can open, view, and modify the Workspace copy with their normal image tools, while the Vault continues to hold the authoritative original and previous versions.

When editing is complete, the image is checked in. Check-in returns the Workspace copy to the Vault, where ImgArchive stores it as a new version rather than overwriting the original or any earlier version. The new version can then be marked as current, while the previous versions remain available for history, comparison, recovery, or further work.

If the edit is abandoned, the checked-out Workspace copy can be discarded without changing the Vault. This check-out and check-in workflow keeps editing flexible while preserving a complete, non-destructive version history.

**Pictures space:** a user-managed area for convenient viewing and lightweight access to images copied out of the Vault or Workspace. It is useful for browsing, sharing locally, or opening images in other applications without exposing the protected Vault files.

Images in Pictures space are copies, not the archive masters. They may be copied from the Vault for viewing, or from the Workspace when a working copy needs to be made easier to access. Editing should normally be done in the Workspace so that finished changes can be returned to the Vault as a managed new version.

Because Pictures space is user-managed, files there can be renamed, changed, moved, or deleted outside ImgArchive. This does not damage the Vault or its version history, but it can leave Pictures space incomplete or inconsistent.

ImgArchive can validate Pictures space by checking that expected copies are present and unchanged. If files are missing or damaged, repair can recreate them by copying clean versions back from the Vault or, where appropriate, from the Workspace.

## Logs and history

**Logs and history:** the record of what ImgArchive has done to the archive, when it happened, and which files or versions were affected. They help make archive activity visible and support safe maintenance, recovery, and troubleshooting.

Operational logs are intended to record tool activity as it happens. They typically include commands run, import and export activity, validation checks, backup actions, repair actions, warnings, and errors. These logs are mainly used to diagnose problems and confirm whether a command completed successfully.

History records are intended to provide a longer-term view of archive changes. They may record image versions, when copies were taken out or returned, backup points, validation results, and repair decisions. This gives the archive a trail of provenance: where an image came from, how it changed, and which version is current.

Logs and history are used to:

* troubleshoot failed imports, exports, backups, validations, or repairs;
* track edits and version changes without relying on memory or file names alone;
* support restore and repair decisions by showing which clean versions or backups are available;
* verify that backup and validation jobs have run as expected;
* provide evidence of provenance for important images and edited versions.

Operational logs are usually treated as working records and may be rotated or cleared over time. History information is intended to be kept for as long as it is useful to the archive, especially where it supports version tracking, backup verification, or recovery.

## ImgArchive Tools

ImgArchive provides command-line tools for managing the protected Digital Vault, User Space, and Workspace across the archive workflow.

The ImgArchive command-line tools support the following main function areas:

* Importing images into the archive
* Managing edits in the Workspace and returning completed work to the Digital Vault as new versions
* Exporting selected images from the archive
* Documenting, cataloguing, and finding images
* Documenting, cataloguing, and finding images
* Maintaining archive integrity and effectiveness
* Managing and supporting backups
* Validating the contents of the Digital Vault, User Space, and Workspace
* Repairing damage in the Digital Vault, User Space, or Workspace

Details of all these tools are in the [Command Reference](/wiki/spaces/ImgaWiki/pages/799047755/Command+Reference).

# What ImgArchive is Not

ImgArchive is a command-line toolset, not a graphical product. However, it can integrate into graphical applications or other user interfaces.

Its design follows a philosophy similar to source control systems like Git or SVN: files are protected, changes managed, and versions preserved. Unlike many source control systems, ImgArchive uses exclusive locks, allowing only one copy of an image to be edited at a time.

This lock-based approach matches typical image editing. If two people edit the same image independently, their changes usually cannot be merged safely; one copy may overwrite the other. Source code can sometimes be merged, though conflicts may still occur. For images, preventing conflicting edits is safer than resolving them later.

ImgArchive does not manipulate image content directly. It is not a replacement for tools like ImageMagick and does not read EXIF data from RAW files itself. Instead, it provides hooks to integrate specialist image-processing and metadata tools into the workflow.

ImgArchive does not use a database as the primary store for image metadata. Metadata stays with the archive files, not hidden inside a separate database. However, ImgArchive integrates SQLite to support fast metadata searching and indexing.