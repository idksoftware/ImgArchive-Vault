# The Vault

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/2225504270/The+Vault>

* * *

The Vault is where your images and metadata are stored. Access to this is restricted allowing ImgArchive to guarantee the integrity of your images and metadata.

# Repositories

A repository is a storage location for managing files. The Archive uses repositories to store images and their metadata in date order. For example: an image `dsc_090016.jpg` dated 20 February 2020 will be stored at `2020/2020-02-20/images/dsc_090016.jpg` and its metadata at `2020/2020-02-20/metadata/dsc_090016.jpg`. To guarantee integrity, all data are checksummed using 64-bit CRC and SHA-256. These checksums are stored in files, which are themselves checksummed to produce a single roll-up checksum.

## Main Repositories

The Vault contains two repositories: Master and Derivative.

* The Master repository contains original images and metadata describing those originals.
* The Derivative repository contains versions of the originals and metadata describing those versions.

## Backup Repositories

Each main repository can optionally have up to two backup repositories. Backups duplicate the main repository and can repair the main copy by replacing any damaged file with a verified backup copy.

# The Vault

The **Vault** is the central, secure storage subsystem of ImgArchive. It holds original photographic assets, derivative versions, associated metadata, primary indexes, and archive configuration.

Direct file-system access to the Vault is restricted to ImgArchive tools (`iavault.exe` and `iaadmin.exe`), ensuring long-term preservation, bit-level integrity, and strict version provenance.

* * *

## 1. Repository Architecture

The Vault partitions image storage into two isolated repositories:

* **Master Repository (**`master`):
    * Serves as the authoritative, immutable store for original camera captures (RAW, JPG, or RAW+JPG pairs).
    * Original files and source metadata are never altered in place, preserving archival authenticity.
* **Derivative Repository (**`derivative`):
    * Stores non-destructive edits, cropped or colour-corrected variants, and export renditions generated from originals.
    * Captures full revision histories and version-specific metadata without modifying the Master asset.

* * *

## 2. Storage Layout & Directory Structure

To ensure scalability and predictable performance, both Master and Derivative repositories organise files into a standardized date-based hierarchy:

$$\text{YYYY} ,/, \text{YYYY-MM-DD} ,/, [\text{images} \mid \text{metadata}]$$

### Example Storage Structure

For an image `dsc_090016.jpg` captured on **20 February 2020**:

```java
<RepositoryRoot>/
└── 2020/
    └── 2020-02-20/
        ├── images/
        │   └── dsc_090016.jpg            <-- Image binary
        └── metadata/
            └── dsc_090016.jpg            <-- Associated metadata record
```

This layout provides:

* **Separation of concerns:** Image binaries and metadata records reside in dedicated adjacent subdirectories.
* **Predictable access paths:** Archival tools can locate assets directly by date without traversing the entire tree.

* * *

## 3. Data Integrity & Checksum Verification

ImgArchive enforces a multi-tier integrity model to prevent bit-rot, silent disk corruption, and unauthorized modifications:

1. **Dual checksum calculation:**
    * **64-bit CRC:** Used for rapid image address lookup, indexing, and fast validation.
    * **SHA-256:** Cryptographic hash that guarantees bit-for-bit file integrity.
2. **Hierarchical roll-up checksums:**
    * Checksums for images and metadata within a date partition are recorded in index/validation files.
    * These checksum files are hashed into a top-level roll-up checksum, allowing fast full-archive verification sweeps.

* * *

## 4. Primary Configuration & Index Structure (`pi`)

In addition to image repositories, the Vault maintains the archive's internal state in the primary configuration directory, controlled by the Primary Index (`pi`):

| Component / Folder | Description |
| --- | --- |
| `pi/index` | Primary archive index for rapid asset lookups. |
| `pi/imageid` | Mapping table linking CRC hashes to physical image addresses. |
| `pi/metadata` & `pi/csvdb` | Master metadata catalog and CSV attribute database. |
| `pi/history` | Comprehensive lifecycle and audit history for each asset. |
| `pi/chkout` | Asset locking status, check-out tracking, and soft-delete markers. |
| `pi/propidx` | Indexed metadata properties for tag and facet searches. |
| `pi/sequence` | Global sequence registers that ensure monotonic record ordering. |
| `config/` & `system/` | Core engine configuration, templates, and runtime files. |

* * *

## 5. Backup, Resilience & Self-Healing

To protect against hardware failure, each main repository can be paired with up to two dedicated backups:

* **Master Backups:** `MasterBackup1`, `MasterBackup2`
* **Derivative Backups:** `DerivativeBackup1`, `DerivativeBackup2`

```java
┌─────────────────────────┐         ┌─────────────────────────┐
│    Master Repository    │ ──Sync──│     MasterBackup 1      │
│  (Primary Storage Disk) │ ──Sync──│     MasterBackup 2      │
└─────────────────────────┘         └─────────────────────────┘
┌─────────────────────────┐         ┌─────────────────────────┐
│  Derivative Repository  │ ──Sync──│   DerivativeBackup 1    │
│  (Primary Storage Disk) │ ──Sync──│   DerivativeBackup 2    │
└─────────────────────────┘         └─────────────────────────┘
```

### Storage Best Practices

* **Dedicated disks:** Primary repositories and backups should use physically distinct storage volumes to eliminate single points of failure.
* **Self-healing / repair:** If an integrity check detects corruption, ImgArchive can repair the asset by copying a verified, checksum-matching replacement from a backup mirror.

* * *

## 6. Vault Administration Commands

Repository paths, backups, and verification tasks are managed with ImgArchive command-line tools:

### Inspect Current Vault Configuration

```java
# View Master repository and backup status
iaadmin show --setting=master
# View Derivative repository and backup status
iaadmin show --setting=derivative
```

### Configure Storage Paths & Enable Backups

```java
# Set Master repository location
iaadmin config --folders MasterPath="D:\ImgArchive\Master"
# Configure and enable Master Backup One
iaadmin config --master BackupOne="E:\ImgArchive\MasterBackup1"
iaadmin config --master BackupOneEnabled=Enabled
```

### Verify Vault Integrity

```java
# Perform consistency and checksum verification across the archive
iavault verify --archive /path/to/archive
```