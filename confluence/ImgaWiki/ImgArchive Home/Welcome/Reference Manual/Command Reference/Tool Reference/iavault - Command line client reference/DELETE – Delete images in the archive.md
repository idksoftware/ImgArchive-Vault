# DELETE – Delete images in the archive

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/800948400/DELETE+Delete+images+in+the+archive>

* * *

SYNOPSIS  
iavault delete [--scope=<scope-address>] [--image=<image-address>]  
[--comment=<text>] [--force] [--version=<num>] [--keep]  
[--format-type=<type>] [--file=<filename>]  
[--quiet] [--silent]

DESCRIPTION  
Marks images as deleted in the archive. Images can be restored with undelete.

OPTIONS  
-a, --scope=<scope-address> Scope address for deletion

```java
--image=<image-address>      Specific image to delete

-c, --comment=<text>         Comment explaining deletion

-F, --force                  Force deletion without confirmation

-v, --version=<num>          Delete specific version
                             Default: all versions

--keep                       Keep image files locally

-l, --logging-level=<level>  Logging level

--format-type=<type>         Output format

--file=<filename>            Write output to file

-Q, --quiet                  Minimal output

-S, --silent                 No output to terminal
```

EXAMPLES  
iavault delete --image=2023-06-15/IMG_1234.jpg --comment="Duplicate"  
iavault delete --scope=2023-01 --force  
iavault delete --scope=2023-06-15 --keep

# Name

  
_**iavault delete <options>**_

## Synopsis

  
iaarc delete [-q | –quiet][--setting=<Option>]

delete --scope=2016-12-25

## Description

  
This command allows you to delete images from the archive. Images are removed from the User space but only marked as deleted in the Vault. In addition the metadata document is also marked as deleted by changing it's extension to $$$. This ensures that the image is not indexed by text based search engines.

This allows deleted images to be reinstated using the Undelete command.

Alternate Names

None.

Changes

Working copy, repository

Accesses Repository

Yes

Options

Examples