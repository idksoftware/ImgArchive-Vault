# Version Metadata Data Structure

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/2730721286/Version+Metadata+Data+Structure>

* * *

Version metadata describes a single stored "version" of an image in the archive. It explains the changes made to each checked-in image.

This Metadata is used to track per-version properties (for derivative versions). Each entry represents one version of an image.

The Metadata contain is as follows:

* Sequence id of this version in the primary index
* The Version number.
* The database ID in Master databease or the Derivitives database.
* The file name in the form NameYYYYMMDDVVV.ext
* The orginal file name
* The file path in the database
* CRC of the current version image file
* Sha256 of the current version image file
* Universally unique identifier for the image/version.
* File size in bytes.
* Last-modified timestamp of the file.
* Creation timestamp of the file.
* Timestamp when this version was added to the archive.
* Free-form comment attached to the version.
* Author/uploader of the version.
* Longer description or caption for the version.