# Command Syntax and Operation

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/2689499139/Command+Syntax+and+Operation>

* * *

The CLI (command-line interface) uses a consistent form and syntax across all command-line applications.

The form is:

<command-application-name> <sub-command> <arguments>

#   
FORMAT SPECIFICATIONS

IMAGE ADDRESS FORMAT  
<date>/<image-name>

```java
Examples:
    2023-06-15/IMG_1234.jpg
    2023-06/vacation.jpg
    2023/photo.jpg
```

SCOPE ADDRESS FORMAT  
Date ranges or patterns to filter images:

```java
Examples:
    2023-06-15              Specific date
    2023-06                 Specific month
    2023                    Entire year
    2023-01:2023-06         Date range (January to June 2023)
```

WHERE CONDITION FORMAT  
{property:value,property2:value2,...}

```java
Examples:
    {rating:5}
    {date:2023-06,keywords:vacation}
    {status:draft,rating:4}
```

PROPERTY FORMAT  
property=value or property:value

```java
Examples:
    rating=5
    keywords:sunset,beach
    album:vacation
```

DATE FORMAT  
YYYY-MM-DD

```java
Examples:
    2023-06-15
    2023-12-31
```

OUTPUT FORMAT TYPES  
Human Human-readable text (default)  
xml XML format  
json JSON format  
html HTML format  
csv Comma-separated values

METADATA DISPLAY TYPES  
All All metadata (default)  
brief Brief summary  
file File information  
camera Camera/EXIF data  
hash Hash values

LIST TYPES (for status/history/journal)  
all All entries  
checked-out Checked out images only  
checked-in Checked in images only  
deleted Deleted images only  
ok Successful operations only  
warnings Operations with warnings  
journal Journal entries

REPOSITORY TYPES  
master Master repository  
derivative Derivative repository

#   
EXIT CODES

CODE MEANING DESCRIPTION

* * *

0 Success Operation completed successfully  
1 Warnings Operation completed with warnings  
2 Errors Operation failed with errors  
3 Fatal Fatal error occurred

#   
ENVIRONMENT VARIABLES

TEMP / TMP System temporary folder location  
IMGARCHIVE_HOME ImgArchive home directory override

#   
CONFIGURATION

CONFIG FILE LOCATION  
<ImgArchive Home>/config/config.dat

WORKSPACE LOCATION  
Managed by workspace commands

ARCHIVE LOCATION  
Defined in configuration file