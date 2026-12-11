# GET – Get images from archive to User Spaces

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/799375762/GET+Get+images+from+archive+to+User+Spaces>

* * *

SYNOPSIS  
iavault get [--scope=<scope-address>] [--image=<image-address>]  
[--user-space=<space>] [--comment=<text>] [--force]  
[--version=<num>] [--format-type=<type>] [--file=<filename>]  
[--quiet] [--silent]

DESCRIPTION  
Retrieves images from the archive to the workspace without checking them out.

OPTIONS  
-a, --scope=<scope-address> Scope address to limit get operation

```java
--image=<image-address>      Specific image address

--user-space=<space>         Target user space for the images

-c, --comment=<text>         Comment for this operation

-F, --force                  Force get, overwriting existing files

-v, --version=<num>          Specific version to retrieve
                             Default: latest

-l, --logging-level=<level>  Logging level

--format-type=<type>         Output format

--file=<filename>            Write output to file

-Q, --quiet                  Minimal output

-S, --silent                 No output to terminal
```

EXAMPLES  
iavault get --image=2023-06-15/IMG_1234.jpg  
iavault get --scope=2023-06 --version=2  
iavault get --scope=2023 --user-space=backup

# Name

_**iavault get <options>**_

## Synopsis

iavault get [-q | –quiet] --user-space=[workspace | pictures | both] [--scope=[]] --comment=[--force]

## Description

This command gets images into the user spaces. In the case of the workspace, without checking out. This allows users to get images out of the archive into the user space to browse images and in the case in case of the workspace editing them. Images that are selected for editing can be checked out in the normal way. If images in the workspace have been edited before being checked out, the checkout will not replace those images checkout will complete but warn you that the image in the workspace is not the same as the one in the archive. This is to stop accidental over-writing images that have been edited before before being checked-out.

The carry out a clean checkout you need to use the force option, to force images to be over-written. this will lead to the edits to be lost. To Clean up can be used to remove all unedited images.

## Options

* `-q` or `--quiet`: Suppresses non-essential output.
* `--user-space=<workspace | pictures | both>`: Selects the destination user space for retrieved images.
* `--scope=<scope>`: Fetches only images that match the specified archive scope. See Image Addresses and Address Scope for more details.
* `--out=<plain | xml | json | html>`: Sets the output format.
* `--file=<filename>`: Writes the output to the specified file.
* `--comment=<text>`: Adds a comment to the get operation.
* `--force`: Overwrites existing files in the selected user space.

## Syntax

`iavault get [-q | --quiet] --user-space=<workspace | pictures | www> [--scope=<scope>] [--out=<plain | xml | json | html>] [--file=<filename>] [--comment=<text>] [--force]`

* `-q` or `--quiet`: suppress non-essential output.
* `--user-space=<workspace | pictures | both>`: choose the destination user space for the retrieved images.
* `--scope=<scope>`: limit retrieval to images matching the supplied scope. Use `all` to retrieve the complete archive.
* `--out=<plain | xml | json | html>`: set the output format.
* `--file=<filename>`: write the output to the specified file.
* `--comment=<text>`: add a comment to the get operation.
* `--force`: overwrite existing files in the selected user space.

## Examples

`iavault get --user-space=pictures --scope=all`: get all images from the archive into the pictures user space.

`iavault get --user-space=workspace --scope=<scope>`: get only the images matching a specific scope into the workspace.

`iavault get --user-space=workspace --scope=project/album --comment="Preparing images for review"`: add a comment to record why the get operation was run.

`iavault get -q --user-space=pictures --scope=all`: run in quiet mode and suppress non-essential output.

`iavault get --user-space=workspace --scope=all --out=json --file=get-results.json`: write JSON output from the operation to a file.

`iavault get --user-space=workspace --scope=all --force`: force existing workspace files to be overwritten.

**Warning:** Use `--force` with care. It can overwrite workspace files that have been edited but not checked out, causing those edits to be lost.