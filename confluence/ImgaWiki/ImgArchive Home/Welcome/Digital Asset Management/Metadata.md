# Metadata

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/799376426/Metadata>

* * *

# ImgArchive metadata overview

ImgArchive uses metadata to make photographs easier to find, verify and manage. Instead of manually opening hundreds of files to identify the right image, you can search by details such as author, copyright, date taken, camera settings, location, keywords, checksums and archive identifiers.

## Executive summary

* Metadata is information about an image. It can describe the file, the camera, the subject, ownership, rights and archive-specific identifiers.
* ImgArchive combines metadata from templates, file attributes, EXIF data, generated identifiers and user-entered descriptions.
* Templates reduce repeated work by applying common information, such as author and copyright, to many images.
* Checksums help detect accidental changes and reduce duplicate imports.
* Unique identifiers and sequence numbers make each image easier to track within the archive.

## Why it matters

Good metadata turns a folder of images into a searchable archive. It reduces the time needed to find images, improves consistency, supports copyright and usage information, and helps confirm that archived files have not been accidentally changed.

## What metadata is

Metadata is information that describes other data. For photographs, it records useful details about the image, the file, the camera, the location, ownership and the context of the photograph. A simple example is a hashtag: adding keywords to an image makes it easier to find matching images later.

Metadata has long been used in library catalogues and has since developed into digital standards for different fields. In photography, standards such as EXIF and IPTC define common ways to store and exchange image information.

# How ImgArchive manages metadata

ImgArchive stores metadata as asset properties for each image. These properties are organised into groups such as file information, camera information, location information, rights information and archive identifiers.

## Metadata sources

ImgArchive builds metadata from several sources. Each source adds value, but some require more manual effort than others.

| Source | Purpose | How it is created |
| --- | --- | --- |
| Base template information | Applies common details such as author and copyright. | Read from template files in the templates folder. |
| Image file information | Records file-level details such as name, path, size and timestamps. | Generated automatically from the file attributes. |
| EXIF information | Records camera and capture details such as date taken, exposure and GPS data where available. | Read from the image file, or from an external EXIF reader when required. |
| Tool-generated information | Adds checksums and identifiers used for verification and archive management. | Generated automatically by ImgArchive. |
| User-edited information | Adds meaningful descriptions, keywords and context that only a person can provide. | Entered manually for individual images or through bulk templates. |

## Base template information

Base templates contain default metadata that applies to most images in the archive. For example, if one photographer submits all images, the base template can include that photographer’s name and copyright details. This avoids re-entering the same information for every import.

## Image file information

ImgArchive reads basic file attributes automatically, including:

* creation date and time
* modified date and time
* file size
* file name
* file path within the archive

ImgArchive also generates CRC and MD5 checksums from the image file. A checksum acts like a fingerprint: if the file changes, even by one byte, a newly generated checksum will not match the original value.

Checksums are useful for detecting accidental modification, checking whether two files are different, and preventing duplicate images from being added to the archive. MD5 is no longer recommended for cryptographic security, but it remains useful for detecting unintentional file changes.

## Unique identifiers

ImgArchive generates a UUID-style identifier for each image. A UUID is designed to be unique and is typically based on time, machine information and random data. ImgArchive can also use a sequence identifier within the archive. If a database is used, the database generates this value; otherwise, ImgArchive can maintain an increasing sequence number in configuration.

## EXIF standard information

EXIF is a photography standard used by most camera manufacturers to store information inside image files. Typical EXIF fields include image size, orientation, date and time taken, ISO, aperture, exposure, flash use and GPS location where available.

ImgArchive can read basic EXIF information from JPG images. For complete EXIF support, or for formats other than JPG, ImgArchive can use an external reader such as ExifTool. The archive can use the external reader only when built-in EXIF reading fails, or it can be configured to use the external tool by default.

## Bulk-entry metadata

Bulk-entry metadata is useful when importing a group of related images, such as photographs from the same shoot, subject or location. Images should be placed in the same folder before import. During import, a template can be associated with that folder so all related images receive the same metadata.

See [Metadata Template](/wiki/spaces/ImgaWiki/pages/807141377/Metadata+Template).

## Unique image metadata

Unique image metadata is entered for individual images. It takes the most time, but it can add the most value. For example, a description such as “James blowing out candles on his fifth birthday” makes the image much easier to find later.

## Metadata templates

Metadata templates are text files that contain metadata keywords and values. They can be layered so general information is applied first and more specific information overrides it later. For example, a base template may apply your author and copyright details, while a later template may replace those values when archiving images for a friend.

Templates are read from top to bottom. A template can include other templates, and included templates are processed when the include statement is encountered. At the end of processing, ImgArchive has an in-memory set of metadata values that can be extended with EXIF data and user-entered metadata.

To create a base template, copy `template.dat` to `base.dat`, then uncomment and update the fields you need. For example, the author field can be set to the correct name for the archive.

## IPTC standards support

ImgArchive supports a subset of IPTC metadata fields. These fields help record rights, creator, contact and source information.

| Field | Description |
| --- | --- |
| SourceUrl | Source URL |
| UsageRights | Usage rights |
| CopyrightURL | Copyright URL |
| Headline | Headline |
| Category | Category |
| Source | Source |
| Instructions | Instructions |
| Creator | Creator |
| JobTitle | Job title |
| Address | Address |
| City | City |
| State | State |
| PostalCode | Postal code |
| Country | Country |
| Phone | Phone |
| Email | Email |
| WEBSite | Website |

See [IPTC Standards support](/wiki/spaces/ImgaWiki/pages/1729527809/IPTC+Standards+support).

## Examples

* **Finding a birthday photo:** add a description such as “James blowing out candles on his fifth birthday” and include useful keywords such as birthday, James and candles.
* **Applying copyright to every image:** add the author and copyright values to the base template so they are applied automatically during import.
* **Importing a photo shoot:** place all images from the shoot in one folder and apply a bulk metadata template for the event, location and subject.
* **Detecting changed files:** compare the current checksum with the checksum generated at import. A mismatch indicates that the file has changed.