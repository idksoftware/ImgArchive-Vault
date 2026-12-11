# TEMPLATE – Manage metadata templates

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/800948454/TEMPLATE+Manage+metadata+templates>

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

iaarc `template`<options>

## Synopsis

`iavault template [–out=<options>] [–file=<filename>]`

## Description

This command manages the metadata templates. These templates enable you to bulk input metadata into the metadata associated with your images. The client (iavault.exe) is normally run with non-administrative permissions and therefore will only be able to update the current template and not any others. This can be done using the amination tool (iaadmin.exe). However the templates that would be applied can be shown using this command.

This command has two functions:

* To display the templates to be applied to the image metadata.
* Allow you to update the current templates.

## Options

To display the templates to be applied to the image metadata.

--repo=[ master | derivative] or [ m | d ]

This selects the repository to be used. For example

`iavault template` --repo=master

Leaving out the --repo option will default to --repo=master

Example:

`iavault template`--level=all

This will list all the properties in both base and current.

Will print the complete master template to be applied to an original image. Note the default is to show all the templates to be applied.

--level=[ base | current | all ] or [ b | c | a ]

This allows you to select the base, current or all (complete template). For example

`iavault template` --repo=master --level=base

Will print the base master template.

--format-type=[ human | xml | json | html ]

--file=<file path>

To allow you to update the current templates.

--set <label=metadata property>

This allows you to update the current templates by providing a label property label along with metadata value.

Example:

`iavault`template --archive=master --set Maker=Sony

This will update the current master template. the property “Maker” will be updated with the value “Sony”

–out :

Output type: text, xml, json or html.

## Syntax

  
out=[plain] | [xml] | [json] | [html]

–file :

output file name.  
Syntax:

file=<filename>