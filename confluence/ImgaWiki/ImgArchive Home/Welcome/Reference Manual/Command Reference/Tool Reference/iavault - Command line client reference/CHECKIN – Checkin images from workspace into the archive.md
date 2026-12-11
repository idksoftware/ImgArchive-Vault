# CHECKIN – Checkin images from workspace into the archive

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/800948382/CHECKIN+Checkin+images+from+workspace+into+the+archive>

* * *

# Name

Checking in of images

_**iavault checkin <options>**_

Or

_**iavault ci <options>**_

ci (short for “check in”; not “co”, which is short for “checkout”)

## Synopsis

  
iavault checkin [--scope=<scope-address>] [--image=<image-address>]  
[--comment=<text>] [--force] [--version=<num>]  
[--format-type=<type>] [--file=<filename>]  
[--quiet] [--silent]

## Description

  
Checking in images creates a new version. The new version becomes the latest viewable, and the previous latest moves to the top of the version list. By default, the checked-in version is read-only and serves as the base for any subsequent changes.

If you expect further edits or possible reversals, keep the image checked out. Saving changes to a version lets you revert to that placeholder version if needed. Use the uncheck-out command to reverse a checkout.

ci (short for “check in”; not “co”, which is short for “checkout”)

## Options

The command line options are as follows:

-a, --scope=<scope-address> Limit checkin to the specified scope address

--image=<image-address> Specify image to checkin  
Format: <date>/<image-name>

-c, --comment=<text> Comment describing the changes  
Recommended for version tracking

-F, --force Force checkin and override conflicts

-v, --version=<num> Target version number

-l, --logging-level=<level> Set temporary logging level for this operation

--format-type=<type> Output format

--file=<filename> Write output to file

-Q, --quiet Minimal output

-S, --silent Suppress terminal output

## Examples

`iavault checkin --scope=2017-01-05/DSC00310.JPG`

result:

`Result: Completed successfully`