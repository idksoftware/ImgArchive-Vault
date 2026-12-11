# JOURNAL - Displays the contents of a journal

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/1764229155/JOURNAL+-+Displays+the+contents+of+a+journal>

* * *

SYNOPSIS  
iavault template [--level] [--repo=<type>] [--set=property:value]  
[--format-type=<type>] [--file=<filename>]  
[--quiet] [--silent]

DESCRIPTION  
Manages metadata templates for the repository.

OPTIONS  
-T, --level Show template level

```java
-R, --repo=<type>            Repository type
                             Values: master | derivative

--set=<property:value>       Set template property

--format-type=<type>         Output format
                             Values: Human | xml | json | html

--file=<filename>            Write output to file

-l, --logging-level=<level>  Logging level

-Q, --quiet                  Minimal output

-S, --silent                 No output to terminal
```

EXAMPLES  
iavault template --level  
iavault template --repo=master --format-type=json  
iavault template --set=default-rating:3 --repo=master

# Name

status journal <options>

## Synopsis

status about [–out=<options>] [–file=<filename>]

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