# Metadata Types

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/807337985/Metadata+Types>

* * *

# ImgArchive metadata

ImgArchive metadata describes how image information is created, stored and improved over time. Metadata ranges from automatically generated file and camera data through to manually edited descriptions that make images easier to find in the archive.

## Metadata levels

Each level adds more descriptive value, but usually requires more effort. The lowest levels are generated automatically and provide boilerplate information. Higher levels add bulk template data and image-specific details entered by the user.

Metadata can come from five sources:

1. Base template information
2. Image file information
3. Exif standard information
4. Tool-generated information
5. Hand-edited information

## Base template information

Base template information is default information stored in the templates folder. It contains details that almost all images in the archive should share. For example, if you are the only photographer submitting images, your name and copyright information can be stored in the base template.

## Image file information

Image file information is generated from file attributes, including:

* Creation date and time
* Modified date and time
* File size
* File name
* File path in the archive

ImgArchive also uses the image file to generate CRC and MD5 checksums. These checksums help confirm that an image has not changed since the checksum was created. If even one byte changes, a newly generated checksum will not match the original.

Checksums are used to detect accidental modification and help prevent duplicate images from being added to the archive. CRC collisions are possible but uncommon; MD5 collisions are even less likely during normal archive use. MD5 is suitable here for detecting unintentional changes, not for cryptographic security.

ImgArchive generates a UUID (Universally Unique Identifier) for each image. The UUID is based on time, date and other random data from the computer, giving each image a stable identifier.

All of this information is automatically saved as part of the image asset properties.

## Exif standard information

Exif is a photographic metadata standard used by most camera manufacturers to store information about the image and the camera that captured it. It is normally found in JPG files, although other formats can also contain Exif data.

ImgArchive can read basic Exif information from JPG images. For complete Exif data, or for formats other than JPG, ImgArchive can use an external reader such as ExifTool when installed.

## Tool-generated information

ImgArchive automatically generates identification metadata, including:

* CRC checksum
* MD5 checksum
* UUID for the image
* Sequence identifier within the archive

CRC and MD5 act as fingerprints for an image. They are created from the image data and change when the file changes. The UUID and sequence identifier provide stable ways to identify and reference images within the archive.

## Bulk entry metadata

Bulk entry metadata is second-level template data applied to a set of related images. Most imports contain images from the same shoot, subject or location, so they often share common metadata. Place related images in the same folder, select the appropriate template during import, and ImgArchive applies that template to all images in the folder.

See [Metadata Template](/wiki/spaces/ImgaWiki/pages/807141377/Metadata+Template).

## Unique image metadata

Unique image metadata is applied to individual images and is usually entered by the archive user. It takes the most time, but it can make important images much easier to find. For example, a description such as “James blowing out candles on his fifth birthday” adds searchable context that automatic metadata cannot provide.

## How ImgArchive handles metadata

ImgArchive uses different methods to generate and manage metadata, from base templates and bulk metadata to image-specific user metadata. Template-based data is entered using cascading templates stored in the template folder. A base template might contain default author and copyright details so they are applied to all images in the archive.

### How to set up templates

1. Find the file called `template.dat` in the templates folder.
2. Copy it and rename the copy `base.dat`.
3. Open `base.dat`.
4. Uncomment the fields you need.
5. Update each value, for example `Author = Your Name`.
6. Add more targeted templates for specific shoots, folders or contributors when required.

## Camera-generated metadata

When a camera captures an image, it stores metadata at the same time. This can include image size, orientation, date and time taken, ISO, aperture, exposure, flash use and, in some cases, GPS location. ImgArchive reads basic Exif data and can work with external tools to provide more detailed Exif data when required.

## Metadata templates

Metadata templates attach standard information to images. For example, your own images may use your author and copyright details, while images archived for a friend may need their details instead. Templates can cascade, so base data can be replaced by more targeted data for a specific image set.

Templates are text files containing metadata keywords and values. A template may include other templates. Templates are read from top to bottom, and included templates are processed when the include statement is encountered. The resulting in-memory template is then used for further processing, including Exif metadata and user-defined keyword substitutions.

## Why this matters

Good metadata makes the archive easier to search, protects against accidental file changes, reduces duplicates and preserves important context about each image.