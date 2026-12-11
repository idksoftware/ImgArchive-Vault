# iascrub - Image Archive Remote Storage Backup Manager

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/2623897601/iascrub+-+Image+Archive+Remote+Storage+Backup+Manager>

* * *

## Introduction

**iascrub** is a specialized command-line utility within the ImgArchive ecosystem designed to manage and maintain the integrity of image archives stored on remote backup storage systems. As part of a comprehensive Digital Asset Management (DAM) system tailored for photographers, iascrub serves as a critical data integrity and verification tool for cloud and remote storage mirrors.

## Overview

In the context of digital asset preservation, maintaining multiple backup copies of valuable image files is essential. ImgArchive supports up to three backup devices (such as cloud storage, FTP servers, or external drives) where archived images can be mirrored for redundancy and disaster recovery. **iascrub** acts as the guardian of these remote mirrors, ensuring that backed-up images remain intact, uncorrupted, and consistent with the original archive.

The term "scrub" in iascrub refers to the data scrubbing process—a systematic verification and validation operation that checks stored data for integrity issues, similar to filesystem scrubbing operations found in advanced storage systems like ZFS. This process helps detect and potentially correct data corruption, missing files, or inconsistencies between the local archive and remote backup locations.

## Purpose and Role

iascrub fills a critical gap in the image archive backup workflow:

1. **Data Integrity Verification**: Validates that files stored in remote backup locations match their source counterparts using checksums (CRC and MD5) and metadata comparison
2. **Mirror Management**: Manages the relationship between local archives and remote storage mirrors
3. **Consistency Checking**: Ensures that backup operations have completed successfully and that no data has been lost or corrupted during transfer
4. **Remote Storage Maintenance**: Provides tools to configure, monitor, and verify remote backup devices

Unlike the main ImgArchive client tools that handle day-to-day image management, iascrub focuses specifically on the backend operations that keep remote backups reliable and trustworthy.

## Core Functionality

iascrub operates through a series of commands that provide different aspects of backup management:

### Configuration Management

* Set up and configure remote backup mirrors
* Define connection parameters for various storage backends (FTP, RClone, local disks)
* Manage backup device settings and locations

### Verification Operations

* Compare files between local archive and remote mirrors
* Validate checksums and metadata consistency
* Detect content changes, missing files, renamed files, or corrupted data
* Generate reports on backup integrity status

### Run Operations

* Execute backup synchronization operations
* Process staged cache items for transfer to remote storage
* Manage the two-phase backup process (staging and transfer)

### Monitoring and Reporting

* Display current configuration settings
* Show backup mirror status
* Generate reports in multiple formats (plain text, XML, JSON, HTML)
* Provide detailed information about backup operations

## Architecture

iascrub is built on the same foundation as other ImgArchive tools, utilizing:

* **Mirror Device Abstraction**: Supports multiple backend storage types through a common interface (MirrorDisk, MirrorRClone, etc.)
* **Integrity Manager**: Leverages the CheckDataFile system to track file metadata including size, CRC, MD5 hashes, creation time, and modification time
* **Configuration System**: Reads settings from the ImgArchive home directory's config.dat file
* **Stage Cache**: Uses a two-part transfer process where image information is first staged, then transferred asynchronously

## Integration with ImgArchive Ecosystem

iascrub works in concert with other ImgArchive components:

* **iaadmin**: Handles archive administration and initialization
* **iaarc/isvault**: Manages image checkin, checkout, and versioning operations
* **remotelib**: Provides the underlying cloud backup protocols (FTP, RClone)
* **IntegrityManager**: Supplies the data verification and checksum capabilities

## Command-Line Interface

iascrub follows a modern CLI design with subcommands: