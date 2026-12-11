# IMPORT – import new images to the archive.

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/801079458/IMPORT+import+new+images+to+the+archive.>

* * *

# Name

_**iavault import <options>**_

## Synopsis

iavault import [--source-path=<path>] [--scanfile=<path>]  
[--comment=<text>] [--lightroom] [--imgarchive]  
[--set=[property:value](#)]

## Description

Import images from a source path or scan file into the archive.

To add images to the archive, use the Import command. It imports images from a source folder (for example, the “pictures” folder) or from a folder specified with the source path option.

### OPTIONS

**-p, --source-path=<path>** — Source directory of images to import. Required unless `--scanfile` is used.  
**-P, --scanfile=<path>** — Path to a scan file listing images. Alternative to `--source-path`.  
**-c, --comment=<text>** — Comment to attach to the import.  
**-L, --lightroom** — Import from an Adobe Lightroom catalog.  
**--imgarchive** — Import from another ImgArchive repository.  
**--set=<property:value>** — Set a metadata property during import. Format: `property=value` or `property:value`. Repeatable.  
**--force-date=<date>** — Override all dates with the specified date. Format: `YYYY-MM-DD`.  
**--default-date=<date>** — Use this date when an image has no date. Format: `YYYY-MM-DD`.

### **EXAMPLES**

  
iavault import --source-path=/photos/vacation  
iavault import --scanfile=images.txt --comment="Summer photos"  
iavault import --source-path=C:\Photos --set=event:Birthday --set=year:2023  
iavault import --lightroom --source-path=/Lightroom/Catalog

  

Add or import Images

This describes how images are placed in the archive repository. The DAM term is ingestion. To add or import images, you must know the source folder of the images. The source may be a camera connected by USB, a folder on the computer, or the current folder where iaarc.exe runs. For example, if cmd.exe is open and the current folder is “My Pictures”, all images in “My Pictures” will be imported.

Importing images is a two-part process. First, identify which images to import. Second, import the images into the archive. ImgArchive can perform both steps automatically, or you can split them by using a journal file.

The Journal file.

The journal file lists all images to import. Generate it by identifying the images to import. You can edit the file to add or remove images before importing.

Using the journal file.

Pass the journal file path to the import command on the command line.

These values are mandatory. You can set them via environment variables or the main configuration file.

If a source folder is missing from the configuration, ImgArchive uses the current directory. If the archive folder is missing, ImgArchive uses the platform default. On Windows the default is:

$ProgramData/IDK Software/ImgArchive. See platform defaults.

Examples:

Using defaults:

iaarc import

This command searches the current folder and places any found images in the archive location defined by the IA_HOME environment variable or the platform defaults.

The command-line options are:

-source-folder The folder from which images are taken for archiving.

--quiet No terminal output

--verbose Send all information to the terminal

--logging-level Set the level of detail written to the log file.

--dry-run Run the command without modifying the archive.

-refresh Add images to the archive; if missing or changed, replace archived images with these.

-keep-dups= On finding a duplicate, place the new image in the duplicates folder.

-use-today Force the archive date to today; ignore other dates.

-use-filedate Force the archive date to the image file date. For RAW/JPG pairs, use the RAW file date.

-use-date= Force the archive date to the specified date. Use this when the camera capture date is incorrect.

For example: --use-date=2014.07.12