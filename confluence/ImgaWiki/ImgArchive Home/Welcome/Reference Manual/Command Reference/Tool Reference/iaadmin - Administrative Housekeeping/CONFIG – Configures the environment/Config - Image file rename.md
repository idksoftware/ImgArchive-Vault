# Config - Image file rename

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/2244247558/Config+-+Image+file+rename>

* * *

# NAMING - File Naming Convention

![](https://idk-solutions.atlassian.net/wiki/aa-avatar/557058:c1420587-c174-4732-931b-e2a2ce59c0bb)

By Iain Ferguson

1 min

2

Add a reaction

# Name

isadmin naming <options>

## Synopsis

isadmin naming [-q | –quiet][

## Description

This command sets how ImgArchive renames image files when images are imported into the archive. This only occurs at import time. This allows images to have a more descriptive name than the default DCIM (Digital Camera IMages) standard one that is normally given to the image by the camera.

ImgArchive supports two modes:

No Rename and Rename. No rename and the image file name can be left unchanged. Using the “NoRename” option, ImgArchive will use this mode, However if a image file clashes with one already in the same folder ImgArchive will rename the new image file with a sequence number so the files can be stored together. The alternative is the new file will over-write the old wish is not ideal.

Rename option, this will completely change the image file name used. This new file name follows a template that is used on all image file names contained in the archive. This allows fixed and variable components in the name that will make the image file unique to the storage folder.

An example template:

DSC{Sequence-base16}_{Readabledate-ddmmyyyy}<>[versionn-base10].jpg

If the original image DSC097877.jpg, the keyword is Wales09, the date is 11/04/2009, the sequence is 6745, and lastly the current version is 02, so the new image file name will be:

DSC006745-11042009Wales09[03].jpg

Optional keywords

optional keywords can be added so the file name can be associated as a set. For example: Say that a collection of images where shot at a holiday in Scotland 2008. An optional keyword Scotland08 can be added. Both modes can have keywords added. In the case of the “NoRename” mode a template needs to be defined as to where the keyword is to be included.

Sequence,  
Date,  
Readabledate,  
NoRename

##  Syntax

iaadmin config --rename <options>

## Options

  
iaadmin config --rename <Option=Value>  
Rename=<Enabled|Disabled>] | [PreName=<characters>  
[RenameType=<type>] | [RenameBase=<number base>  
Version=<number base>]

* Rename - enabled/disabled renaming optional functionality
* PreName - add a user defined string before sequence
* RenameType - define type of sequence
* RenameBase - define number base of the sequence if required.
* Version - define number base of the version sequence.

## Returns