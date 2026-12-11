# UNDELETE – Undelete images in the archive

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/799048109/UNDELETE+Undelete+images+in+the+archive>

* * *

SYNOPSIS  
iavault undelete [--scope=<scope-address>] [--image=<image-address>]  
[--comment=<text>] [--force] [--version=<num>]  
[--format-type=<type>] [--file=<filename>]  
[--quiet] [--silent]

DESCRIPTION  
Restores previously deleted images in the archive.

OPTIONS  
-a, --scope=<scope-address> Scope address for undelete operation

```java
--image=<image-address>      Specific image to restore

-c, --comment=<text>         Comment explaining restoration

-F, --force                  Force operation

-v, --version=<num>          Restore specific version

-l, --logging-level=<level>  Logging level

--format-type=<type>         Output format

--file=<filename>            Write output to file

-Q, --quiet                  Minimal output

-S, --silent                 No output to terminal
```

EXAMPLES  
iavault undelete --image=2023-06-15/IMG_1234.jpg  
iavault undelete --scope=2023-06 --comment="Restore June photos"

# Name

iaarc undelete <options>

## Synopsis

iaarc undelete [–out=<options>] [–file=<filename>]

## Description

The command prints the version information.

## Options

–out :

Output type: text, xml, json or html.

## Syntax

  
out=[plain] | [xml] | [json] | [html]

–file :

output file name.  
Syntax:

file=<filename>