# Archiving

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/1962180611/Archiving>

* * *

# Photo archiving in ImgArchive

## Executive summary

* ImgArchive helps preserve photographs by organising images and metadata into a structured archive.
* Archiving starts with an Archive Image Set (AIS), which defines the images to include.
* An Archive Media Plan allocates the AIS across one or more storage Volumes.
* ImgArchive creates a Volume Set, verifies each Volume, and records the results in an Archive Journal.

## Introduction

Preserving photographs through photo archiving helps ensure they remain safe, organised, and accessible for years to come.

Effective digital photo archiving depends on a systematic folder structure and consistent metadata. Together, these make it easier to label, sort, and retrieve specific images.

Metadata provides valuable information about each digital image, including camera settings, date, location, tags, and other descriptive details. ImgArchive uses this information to categorise images and support accurate searching within the archive.

ImgArchive does much of this work for you. It uses a date-oriented folder system and stores metadata for each image in the archive.

ImgArchive can use most common [archiving media](/wiki/spaces/ImgaWiki/pages/1961984010/Archiving+media), such as hard drives and optical drives. Tape can be used, but is not recommended.

## How ImgArchive handles archiving

ImgArchive manages two image repositories:

* **Master repository**: contains the original images.
* **Derivative repository**: contains edited images derived from the originals.

Both repositories are organised in date order and can be used as sources for archiving.

The Archiving process is split into three steps:

1. The selection of images for archiving
2. The creation of a Archive media plan.
3. The execution of the Archive media plan thus, creating archival media.

### The selection of images for archiving

The archiving process can include all images, or a selected set of images, from either repository. Selection criteria can include:

* date range, such as from/to dates
* star rating
* tag values
* other archive criteria

The result is an Archive Image Set (AIS): a file with the `.ais` extension that lists the images to include. The AIS can be edited before archiving to remove any unwanted images.

Note: The full set of criteria used is detailed below:

### The creation of a Archive media plan

The Archive Media Plan defines how the Archive Image Set is allocated across media Volumes. For example, an archive session containing one year of images and metadata may require 549 GB of storage. If each Blu-ray disc stores 50 GB, the Volume Set will need 11 discs.

The Archive Media Plan records the contents of each Volume. This plan is then used to create the Volume Set.

### The execution of the Archive media plan

In this step, ImgArchive creates the archival media as a Volume Set. A Volume Set contains one or more media Volumes.

Each Volume is prepared in sequence using a staging area. For example, if 50 GB Blu-ray discs are used, at least 50 GB of staging storage must be available. ImgArchive generates the contents for each disc in the staging area, copies them to the corresponding Volume, clears the staging area, and repeats the process until every Volume in the Volume Set has been created.

ImgArchive creates an Archive Journal to monitor and verify the Archive Media Plan. After data is written to the archival media, ImgArchive copies it back and compares it with the original data in the staging area. Any mismatch is flagged as a copy error and must be resolved before the archive session is complete.

## Media Volumes

This is the media used in the archive process, For example a set of Blu-ray disks. Each disk will be a Volume. This relates to the physical media being used Blu-ray disks, DVDs, Hard Disks, Tape etc. Each unit of physical media is a Volume.

## Volume set

A Volume set consists of one or more media volumes containing the archived images in the set, plus all the accompanying metadata. For example, if a archiving session consists of a year of images then more than one Blu-ray disks may be need to be used. say 12 Blu-ray disks are used, this will be a 12 disk volume set.

This set of volumes will be numbered with a sequence number, in this case 1 to 12. Each volume in the set will contain a Volume Set Index (VSI) of all the images in the set to enable redundancy. Each volume in the set can then be used to read where a specified images is in the set. In addition this Volume Set Index will be stored within ImgArchive for quick access. The VSI will also contain the date and description of the Volume Set.

## Archive Journal

The contents of the volume set is defined by a Archive Journal. This is a simple list in date order of the images to be archived. This also acts as a check file to validate that the volume set was generated correctly.

The Archive Journal can contain any image in the archive selected by any number of criteria. The simplest would be by date. For example all the image in 2023. However you may only wish to archive the best images