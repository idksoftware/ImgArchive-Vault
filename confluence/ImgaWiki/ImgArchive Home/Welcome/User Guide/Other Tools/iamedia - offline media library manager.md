# iamedia - offline media library manager

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/2900492291/iamedia+-+offline+media+library+manager>

* * *

This tool manages an offline media library for long-term storage of images from your online library in imgarchive.

## Overview

iamedia helps you organise, find and maintain images archived from imgarchive without keeping every storage device connected. It combines a searchable catalogue with records of the physical media holding the original files.

* **Library:** lists the collections managed by the tool.
* **Collections:** group related volumes, such as a set of numbered drives.
* **Volumes:** identify individual storage units and record their contents and storage locations.
* **Catalogue:** links images to their collections and volumes, so you can find an image and connect the correct medium to retrieve it.

Long-term preservation also requires independent copies, checksum verification and migration to replacement media. The sections below explain the library structure and compare storage options, capacities and retention considerations.

## Purpose

iamedia provides a searchable record of images archived from imgarchive and the offline media that hold their original files. Its purpose is to help users locate and retrieve images without connecting every storage device, while supporting long-term preservation through records of copies, integrity checks and media migrations.

## ![content.emoticon.computer](/wiki/s/807067909/6452/18f576f22ddeb100c73f4f9a4dc5e40b0d660db8/_/images/icons/emoticons/72/1f4bb.png) An example usage:

You have 3 years of images in the Master repository and you wish to archive all the images in the Master repository. Using the comand:

`iamedia --repo=master --query=all`

will query the master repository give the size of the master repository and return the size in human readable form.

Master all

Size: 123.9Gb

Using the comand:

`iamedia --repo=master --query=all --media=25gb`

Will query the master repository give the size of the master repository and return the size in human readable form and the number of volumes needed:

Master all

Size: 123.9Gb

Volumes: 5

# The Media Library

This

# The media library manager

An image media library manager maintains a searchable catalogue of images and records where their original files are stored, even when the storage media are offline. For iamedia, this catalogue supports the long-term archiving of images from imgarchive, helping users locate the correct media when they need to retrieve an image.

## The Library

This contains the list of collections maintained by the library. A collection is created by the library manager

## Media collection

A media collection groups related volumes into a named collection. For example, a collection could span several numbered drives as it grows. The collection provides an overall view, while each volume identifies a specific physical storage unit. The catalogue records which volumes belong to each collection and which files are stored on each volume.

A separate collection can hold a second copy, stored elsewhere to protect against loss or damage. Grouping volumes into a collection does not create a backup, so the catalogue should distinguish additional copies from volumes that contain different parts of the collection.

## The catalogue

The catalogue records which volumes belong to each collection and which images each volume contains.

## Catalogue record

### Header

* Identification number
* Name
* Description
* Search criteria
* Number of volumes
* Date and time range

### Volume list

This lists each volume in the catalogue.

* Volume number
* Name
* Description
* Search criteria
* Date and time range

### Image list

This uses a year/day/image hierarchy, organised like a camera roll.

Each image has a metadata record grouped under the day it was taken.

### Finding and maintaining archived images

Users search the catalogue by filename, metadata or collection, identify the relevant collection and volume, then connect or load the volume to retrieve the original file. Checksums help verify that retrieved files match the archived copies. Recording verification results and migrations to replacement media helps keep the archive usable as devices age and storage formats change.

## Media volumes

A media volume is an individually identifiable storage unit, such as an external hard drive, tape cartridge or optical disc. Each volume has a unique identifier linking its physical label to its catalogue record. The record can include the media type, capacity, available space, storage location, date last checked and an inventory of files with their checksums. This lets users identify the volume containing an image without connecting every device.

## media volume record

This details the contents of the volume, which are also listed in the catalogue.

### Volume header

* Volume number
* Name
* Description
* Search criteria
* Date and time range

### Image list

Images use a year/day/image hierarchy, like a camera roll.

Each image has a metadata record grouped by the day it was taken.

## How IAMedia Works

## Types of storage media for offline archiving

Offline archives store files on physical media that are disconnected from a computer or network when not in use. Common options for long-term image storage include:

* **External hard disk drives (HDDs):** High-capacity drives with a relatively low cost per terabyte. They are useful for large image libraries and straightforward backup and recovery. Their moving parts make them vulnerable to knocks and mechanical failure, so handle them carefully and check them periodically.
* **Magnetic tape, such as LTO:** High-capacity removable cartridges suited to large archives. Tape can offer a low cost per terabyte at scale, but requires a compatible tape drive and backup software. Access is sequential, so retrieving individual files can be slower than from a disk. Plan to migrate data as tape formats and hardware change.
* **Optical discs, such as CD, DVD and Blu-ray:** Removable discs suited to smaller collections or additional distribution copies. Write-once discs help prevent accidental overwriting, but have lower capacities than modern disks or tapes. Longevity depends on disc quality, recording quality and storage conditions; a compatible reader must remain available.
* **Solid-state drives (SSDs):** Fast, compact drives with no moving parts, useful for transporting collections and restoring files quickly. They generally cost more per terabyte than HDDs, and unpowered data retention varies with wear and temperature. They should not be the only copy of a long-term archive.
* **USB flash drives and memory cards:** Convenient for transferring files or keeping small secondary copies. Their variable quality, ease of loss and uncertain long-term retention make them unsuitable as the sole archival copy.

### Typical capacities and offline retention

These are indicative capacities per device or cartridge, not limits. Retention means how long data may remain readable while stored offline, not a warranty or a safe interval between checks. Temperature, humidity, media quality, previous wear and access to compatible readers all matter. Capacity figures use manufacturers' decimal units; usable formatted space is lower.

| Media | Typical capacity | Retention and archive planning |
| --- | --- | --- |
| **External HDD** | Portable drives commonly hold 1–5 TB; desktop external drives commonly hold 4–24 TB, with larger models available. | There is no dependable shelf-life guarantee. Use roughly 3–5 years as a replacement planning window, not a promised retention period. Drives may remain readable longer or fail much sooner. Store protected from shocks, heat and moisture; read and checksum the full contents at least annually and migrate if errors appear. |
| **LTO magnetic tape** | Native, uncompressed capacity per cartridge: LTO-7, 6 TB; LTO-8, 12 TB; LTO-9, 18 TB; LTO-10, 30 TB. Advertised compressed capacities assume compressible data; JPEG, video and other already-compressed files usually gain little. | Manufacturers commonly quote up to 30 years under specified archival storage conditions. This is a media-life claim, not a guarantee of future access. Maintain compatible drives and software, test restores regularly, and plan migration within about 5–10 years or sooner if drive support is ending. Compatibility across LTO generations is limited. |
| **Optical discs** | CD-R: 650–700 MB. DVD-R or DVD+R: 4.7 GB single-layer or 8.5 GB dual-layer. Blu-ray: 25 GB single-layer or 50 GB dual-layer; BDXL: 100 GB or 128 GB with a compatible writer and reader. | Ordinary recordable discs may last around 5–20 years, but poor discs or storage can fail earlier and high-quality media can last longer. Some archival-grade write-once products claim 50–100 years or more under specified conditions; do not treat these accelerated-ageing claims as guaranteed real-world retention. Store cool, dry and dark in protective cases, verify after writing and periodically thereafter, and preserve a compatible reader. |
| **SSD** | Consumer external SSDs commonly hold 500 GB–4 TB; 8 TB models are also available. | No universal offline retention period applies. Fresh, lightly used flash may retain data for several years under cool conditions, but wear and heat can shorten this substantially. Client SSD endurance qualification commonly uses one year of unpowered retention at 30 °C at rated end-of-life; this is a test condition, not a guarantee for every drive. Verify every 6–12 months as a precaution and keep an independent copy. Merely powering on an SSD does not reliably refresh all stored data. |
| **USB flash drives and memory cards** | USB flash drives commonly hold 32–512 GB, with 1–2 TB models available. SD and microSD cards commonly hold 32 GB–1 TB; 2 TB models are available where supported. | Retention is highly variable and often unspecified. Claims of up to 10 years usually assume favourable conditions and little wear; heavily used or low-quality media can lose data much sooner. Do not assign a dependable multi-year archival lifetime. Verify every 6–12 months if retaining a secondary copy, and replace or recopy promptly if errors occur. |

**For every medium:** keep at least two independently verified copies on separate devices, with one stored elsewhere. The check and migration intervals above are suggested maintenance practices, not retention guarantees. Record checksums, verification dates and planned migration dates in the catalogue; use the specific manufacturer's storage and retention specifications when available.

# iamedia Tool

This is a comand line tool for managing the offline media library. The storce of the images to be archived will be the two repositories, Master and derivertive. The offline media library con