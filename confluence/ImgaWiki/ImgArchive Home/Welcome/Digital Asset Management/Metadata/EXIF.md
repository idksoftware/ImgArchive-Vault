# EXIF

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/1731625021/EXIF>

* * *

# Exif metadata overview

Exchangeable image file format, officially Exif according to JEIDA, JEITA and CIPA specifications, is a standard that defines the format for images used by digital cameras, including smartphones, and other systems that handle images recorded by digital cameras.

## Background

The Japan Electronic Industries Development Association (JEIDA) produced the initial definition of Exif.

* Version 2.1 of the specification is dated 12 June 1998.
* Version 2.21, which added Adobe RGB support, is dated 11 July 2003.
* The latest version, 2.32, is dated May 2019.

Most digital cameras today encode Exif data into the images they capture.

The metadata tags defined in the Exif standard cover a broad spectrum, including:

* Date and time information: digital cameras record the current date and time and save it in the metadata.
* Camera settings: static information such as the camera make and model, plus image-specific information such as orientation (rotation), aperture, shutter speed, focal length, metering mode and ISO speed.
* Thumbnail: a preview of the picture for the camera LCD screen, file managers or photo manipulation software.
* Descriptions.
* Copyright information.
* Location information.

## Exif readers

Exif readers are software tools that read, and may also write, Exif tags in images. They present Exif tag information in a usable form. For example, Windows Explorer can display Exif information for a camera image in the Details tab of the Properties dialog.

Other readers create a file containing the Exif data or output the information to a terminal window, such as cmd.exe.

ImgArchive includes a basic Exif reader that can read JPG images. See [Basic EXIF reader](/wiki/spaces/ImgaWiki/pages/1732247572/Basic+EXIF+reader).

This reader is fine for JPGs and some other picture formats however to read Propriety RAW formatted Exif information you will need to setup and external Exif reader such as exiftool by Phil Harvey. This tool is free and there are detailed instruction on how to install exiftool in ImgArchive see [External EXIF Reader](/wiki/spaces/ImgaWiki/pages/1731952665/External+EXIF+Reader) .