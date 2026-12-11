# Backing-up the Archive

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/1965195279/Backing-up+the+Archive>

* * *

# ImgArchive backup and archive strategy

This page describes how ImgArchive backs up and archives image repositories. ImgArchive can take advantage of the archive’s date-ordered structure: new images are added to the newest partitions, while existing master images and derived images usually remain unchanged. This makes backup planning more predictable than a typical desktop backup.

The recommended approach is to combine hot, warm and cold backups, maintain journal files for audit and recovery, and follow the 3-2-1 rule: keep three copies, on two media types, with one copy off-site or offline.

## Why ImgArchive backups are different

ImgArchive repositories are organised in date order. As images are added, image numbers increase, so newer images are grouped in the newer parts of the archive and older images remain in earlier partitions. Unlike a general-purpose PC, where files are created, edited and deleted across the disk, an image archive is largely append-only.

ImgArchive separates master and derived repositories. The master repository stores the original managed images, while the derived repository stores generated or edited versions. Keeping these repositories separate helps isolate change, makes it easier to identify what needs backing up, and supports long-term archive integrity.

## Backup types

| Type | Description | Typical use |
| --- | --- | --- |
| **Hot backup** | One or more live copies are written to connected storage as images are imported or edited. | Fast local protection using the primary repository plus Backup One, Backup Two, or both. |
| **Warm backup** | A copy is stored on network-attached or cloud storage. It is usually off-site or separate from the primary storage. | Protection against local hardware failure or site loss. ImgArchive is expected to support internet-based warm backups in future. |
| **Cold backup** | A copy is written to storage that does not require power when stored, such as tape, optical disc, or removable hard disk. | Long-term archive preservation and offline protection. |

## Cold backup strategy

Cold backing up an ImgArchive repository is closer to an archival process than a conventional desktop backup. Because the archive is date ordered and changes are concentrated in the newest partitions, a backup can be defined by repository type and date range.

For example, a backup can include the master repository, the derived repository, or both, for a specified date range. ImgArchive then arranges the matching images into media volumes and groups those volumes into a volume set.

Cold backup media should be reviewed and migrated over time. Hard disks have a limited service life, and optical media quality varies. As storage capacity increases, it may become more efficient to consolidate older archive volumes onto fewer, larger and more reliable media.

## The 3-2-1 backup rule

Use the 3-2-1 rule as the minimum standard for important archive data:

* Keep **three copies**: the primary archive plus two backups.
* Use **two different media types**, such as hard disk and optical media, to reduce shared risk.
* Keep **one copy off-site or offline** to protect against theft, accidental deletion, malware, fire or flood.

More copies can improve resilience, but each additional copy must be managed, labelled and periodically checked.

## Full, differential and incremental backups

| Backup type | What it contains | Benefits | Trade-offs |
| --- | --- | --- | --- |
| **Full** | All selected archive data. | Simple to understand and restore. | Uses the most time and storage. |
| **Differential** | All changes since the last full backup. | Faster than a full backup and easier to restore than a long incremental chain. | Grows larger each day until the next full backup. |
| **Incremental** | Only changes since the last backup, whether that was full or incremental. | Small, fast backups that can be run frequently. | Restore requires the last full backup plus the subsequent incremental backups. |

For ImgArchive, incremental and date-range backups are especially useful because new material is naturally grouped in the newest parts of the repository.

## Journal files

ImgArchive uses journal files to document and control backup and archive operations. A journal file records what needs to be backed up or archived, which volumes are required, and which volumes have been completed.

When a backup starts, ImgArchive creates a journal file containing the required volume list. As each volume is written and verified, it is marked as complete. When every volume is complete, the journal file becomes the permanent history of that backup set.

## Archive volumes and volume sets

An archive volume is one unit of backup media, such as a tape, CD, DVD, Blu-ray disc, or removable hard disk. Each volume contains one or more complete archive partitions.

A volume set is a group of volumes that together contain all or part of the archive. ImgArchive records volume set details such as:

* volume set ID;
* number of volumes in the set;
* total number of partitions;
* total number of images;
* details for each individual volume.

### Volume and volume set labels

Each volume set is given an ID made from the date plus a two-digit unique index. For example, `11052301` represents year `11`, month `05`, day `23`, and set index `01`.

Volumes start at `000` and use three digits. If a volume set contains eleven volumes, the first volume is `11052301-000` and the last is `11052301-010`.

## Staging area

The staging area is temporary working space used to build backup volumes before they are written to the final media. For example, if a backup must be written to DVDs, ImgArchive can create the first few DVD-sized volumes in the staging area, allow those volumes to be written to disc, and then create the next batch.

This process continues until every volume required by the volume set has been created, written and marked complete in the journal file.

## Querying the archive

Querying the archive is often the first step in planning a backup. A query returns the volumes required for a selected backup scope.

* `FullQueryType`: returns the complete list of volumes required for a full archive backup.
* `fromLastType`: returns the volumes required to back up changes since the last archive or backup operation.

## Backup process

The backup process creates and completes the volumes listed in the journal file. A typical cold backup process is:

1. Query the archive to identify the required backup scope.
2. Create a journal file for the backup set.
3. Create the next batch of volumes in the staging area.
4. Write the staged volumes to the backup media.
5. Mark completed volumes in the journal file.
6. Repeat until the full volume set is complete.
7. Store the journal file as the audit record for the backup.

The backup process uses these commands:

| Command | Purpose |
| --- | --- |
| `StartBackupSet` | Starts a backup set and prepares the first volumes. |
| `NextBackupSet` | Creates or advances to the next set of volumes. |
| `CompletedBackupSet` | Marks a backup set or volume batch as completed. |
| `UndoCompletedBackupSet` | Reverses a completion mark if a volume needs to be recreated or corrected. |

## Checking and restoring the archive

Run `CheckArchive` to verify whether the archive is intact. If inconsistencies are found, ImgArchive reports the affected partitions so they can be restored from backup.

Temporary and permanent lock files help protect the archive state during operations. Permanent lock files are managed by manifest files so they can be restored if the archive is lost and rebuilt from backup.

Mirror archives can provide a consistent backup of the primary archive and can also be used as a read-only version of the archive.

## Command format

ImgArchive commands are passed in an XML command file. Commands can also be passed on the command line using this general format:

```bash
imgarch [command] [xml-file-path] [options]
```

Common commands include:

* `Create`
* `Import`
* `Export`
* `TagUpdate`

If a command is supplied without an XML file path, ImgArchive looks for a default XML command file. If no default file is found, the command fails.

## Data verification and manifest files

One of the primary goals of ImgArchive is to keep archive file data intact. Manifest files maintain the integrity information needed to verify and restore managed files.

Each managed file has a manifest entry containing:

* **Filename**: the name of the managed file.
* **MD5**: the MD5 signature of the file.
* **CRC**: the cyclic redundancy check value.
* **Size**: the file size.
* **Last modified**: the date and time the file was last changed or added.

Image manifest files are themselves managed by partition manifest files. Partition manifest files are then managed by the master manifest file. This layered structure allows ImgArchive to verify individual images, partitions and the archive as a whole.

### System last modified file

The system last modified file records the last time the archive was modified while its integrity was intact. If archive files are updated but this file is not updated, the archive is inconsistent and the affected files may need to be rolled back.

### Archive integrity scanning

During an integrity scan, ImgArchive:

1. Checks image manifest files for inconsistencies.
2. Reads the system last modified file.
3. Reads each managed image entry in turn.
4. Calculates the file size, CRC and MD5 checksum.
5. Compares the calculated values with the manifest values.
6. Reports files or partitions that require restoration.

## Migrating the archive

Archive storage media should be migrated before it becomes unreliable or obsolete. This applies to both backup media and primary archive media. Periodic migration also provides an opportunity to consolidate older volumes onto newer, larger and more reliable storage.