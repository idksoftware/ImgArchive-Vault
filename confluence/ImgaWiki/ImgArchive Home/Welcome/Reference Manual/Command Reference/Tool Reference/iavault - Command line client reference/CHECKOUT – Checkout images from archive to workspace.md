# CHECKOUT – Checkout images from archive to workspace

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/799048085/CHECKOUT+Checkout+images+from+archive+to+workspace>

* * *

# Name

_**iaarc checkout <options>**_

Short for “checkout”; not “ci”, which is short for “checkin”)

## Synopsis

iavault checkout [--scope=<scope-address>] [--image=<image-address>]  
[--comment=<text>] [--force] [--version=<num>]  
[--format-type=<type>] [--file=<filename>]  
[--quiet] [--silent]

## Description

  
Checking out an image informs the archive that an image is to be edited. the checked out image will be placed in the Workspace under it’s address i.e. _2025-06-04/DSC-98645.jpg_ will be placed in _(path to workspace)/Workspace/2025/2025-06-04/DSC-98645.jpg._

On checking out an image the image will be changed to read/write enabling the imaged to be edited. By informing the archive that it is to be edited the archive can list all the checked out images and whether any edits have been made. If an image has changed then those changes can be checked back in (checked-in) to the archive and the changes are captured in the image as a new version.

### Checkout exceptions

This is where a clean check-out can not be made. A clean check-out is where an image to be edited, is checked-out into the Workspace where the location the images is to be checked-out is emply or the image file at that location is the same as the image file to be checked-out, i.e. the existing Workspace and checked-out image files are the same.

If images has been put into the Workspace using the Get command then images in the Workspace then edited.

On the check-out command, the checked out file may over-write the edited images. Two options, one allow the checked out image over-write the edit image or allow the edited image to not be overwritten. By default, the edited image is not overwritten. However sometimes a clean checkout is required. To anable this the --force option as part of the check-out command.

## Options

Checkout has the following options:

-a, --scope=<scope-address> Scope address to limit checkout  
Format: date-range or pattern

--image=<image-address> Specific image address  
Format: <date>/<image-name>

-c, --comment=<text> Comment describing the checkout

-F, --force Force checkout even if conflicts exist Force checkout of an image. If an image with the same name exists in the workspace, the command does not overwrite it by default. Use --force to overwrite the workspace copy; the command then records the image as checked out.

-v, --version=<num> Specific version to checkout  
Default: latest

--format-type=<type> Output format  
Values: human | xml | json | html | csv

--file=<filename> Write output to file

-Q, --quiet Minimal output

-S, --silent No terminal output

**--scope**

Limits the checkout to a set of images: a single image, a selected group, or all images in the archive. The scope argument uses an image address to locate images by date, filename, and file extension.

See [Image Addresses and Address scope](/wiki/spaces/ImgaWiki/pages/1881440257/Image+Addresses+and+Address+scope) for the complete reference.

### Address Scope Syntax

```java
<date-scope>/<filename-scope>.<extension-scope>|<version-scope>
```

Each part can be a literal value, a wildcard, or a range where supported.

* **Date scope** — `<year>-<month>-<day>`, for example `2025-05-11` or `2025-05-*`.
* **Filename scope** — the filename without the extension, for example `DSC89678` or `*`.
* **Extension scope** — the file extension without the leading period, for example `nef`, `jpg`, or `*`.
* **Version scope** — an optional version number or range, for example `|<001:099>`.

The asterisk (`*`) is a wildcard that matches any value in that part of the scope.

| Scope | Meaning |
| --- | --- |
| `*-*-*/*.*` | All images in the archive |
| `2022-01-*/*.*` | All images from January 2022 |
| `2025-05-11/*.*` | All images stored on 11 May 2025 |
| `2025-05-11/*.nef` | All NEF files stored on 11 May 2025 |
| `2025-05-11/DSC89678.nef` | A single specific image |

## Examples

iavault checkout --image=2023-06-15/IMG_1234.jpg  
iavault checkout --scope=2023-06 --comment="Edit June photos"  
iavault checkout --scope=2023 --force --version=3

  
`iavault checkout --scope=2017-01-05/DSC00310.JPG`

result:

`Result: Completed successfully`