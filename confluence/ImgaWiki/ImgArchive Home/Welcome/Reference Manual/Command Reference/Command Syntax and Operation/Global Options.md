# Global Options

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/1697546276/Global+Options>

* * *

-p --source-path=<path> Source path of the images  
-P --scanfile=<path> Scan file path  
-d --dist-path=<path> Destination path  
-a --scope=<scope-address> Address scope for operations  
-c --comment=<text> Comment for operations  
-v --version=<num> Version number  
-F --force Force operation without prompts  
-Q --quiet Quiet mode (minimal messages)  
-S --silent Silent mode (no terminal output)  
-l --logging-level=<level> Temporary logging level  
-w --where=<condition> Where condition {value1,value2,...}  
-R --repo=<type> Repository template (master/derivative)  
-e --events Generate UDP progress events  
-L --lightroom Import from Lightroom  
-T --level Template level  
-n --name=<name> View or journal name  
-u --update=<value> Update item value  
-U --settup Show setup information

--image=<address> Image address: <date>/<image-name>  
--format-type=<type> Output format: Human|xml|json|html|csv  
--display=<type> Display type: All|brief|file|camera|hash  
--select=<columns> Select columns: column1,column2,...  
--ident=<type> Identifiers: tags|keyw|Cat  
--set=prop:value Set property value  
--del=prop:value Delete property value  
--master=<yes|no> Use master template  
--current=<yes|no> Use current settings  
--file=<path> Output file path  
--from-date=<date> From date (YYYY-MM-DD)  
--to-date=<date> To date (YYYY-MM-DD)  
--force-date=<date> Override all dates (YYYY-MM-DD)  
--default-date=<date> Default date if none found (YYYY-MM-DD)  
--user-space=<space> User space specification  
--list=<type> List type filter  
--type=<type> Type specification  
--sync Synchronize operation  
--keep Keep files locally  
--imgarchive ImgArchive repository source

GLOBAL OPTIONS (available for most commands)

Each command accepts the following global options.

You can control command output in several ways:

`--silent` — suppress normal command output; the command runs without routine messages. Errors may still appear.  
**Example:** `mycommand --silent`  
**Example with output file:** `mycommand --silent --file=results.json`

`--quiet` — reduce output to essential information such as warnings, errors, or final results.  
**Example:** `mycommand --quiet`  
**Example with another option:** `mycommand --quiet --format-type=json`

`--format-type=[human | xml | json | html]` — set the output format: `human` for readable text, `xml` for XML, `json` for JSON, or `html` for HTML.  
**Human example:** `mycommand --format-type=human`  
**JSON example:** `mycommand --format-type=json`  
**XML example:** `mycommand --format-type=xml`  
**HTML example:** `mycommand --format-type=html`

`--file=<file path>` — write command output to the specified file instead of the terminal.  
**Text file example:** `mycommand --file=output.txt`  
**JSON file example:** `mycommand --format-type=json --file=output.json`  
**HTML file example:** `mycommand --format-type=html --file=report.html`

```java
-Q, --quiet                      Quiet output mode (minimal messages)
-S, --silent                     Silent output mode (no terminal output)
-l, --logging-level=<level>      Set temporary logging level
-e, --events                     Generate UDP progress events
--format-type=<type>             Output format: Human | xml | json | html | csv
--file=<filename>                Output file path
```

## Image Addresses and Address Scope

The `--scope` argument is used by commands such as `checkout`, `checkin`, `get`, `delete`, `export`, and others. See [Image Addresses and Address scope](/wiki/spaces/ImgaWiki/pages/1881440257/Image+Addresses+and+Address+scope) for the complete reference.

Many commands accept a `--scope` argument to identify a single image or a range of images within the archive. The scope argument uses an **image address** to locate images by date, filename, and file extension.

### Image Address

Every image in the archive has a unique address. The address is based on the date the image was stored. The full image address takes the form:

```java
<date-address>/<image-name>
```

For example: `2021-04-13/5167.png`

### Address Scope Syntax

The address scope extends the image address to support wildcards and ranges, allowing a single command to act on multiple images at once.

```java
<date-scope>/<filename-scope>.<extension-scope>|<version-scope>
```

* **Date scope** — `<year>-<month>-<day>`, for example `2025-05-11` or `2025-05-*`.
* **Filename scope** — the filename without the extension, for example `DSC89678` or `*`.
* **Extension scope** — the file extension without the leading period, for example `nef`, `jpg`, or `*`.
* **Version scope** — an optional version number or range, for example `|<001:099>`.

The asterisk (`*`) is a wildcard that matches any value in that part of the scope.

**Examples:**

| Scope | Meaning |
| --- | --- |
| `*-*-*/*.*` | All images in the archive |
| `2022-01-*/*.*` | All images from January 2022 |
| `2025-05-11/*.*` | All images stored on 11 May 2025 |
| `2025-05-11/*.nef` | All NEF files stored on 11 May 2025 |
| `2025-05-11/DSC89678.nef` | A single specific image |

For full details on date ranges, filename ranges, and version scopes, see [Image Addresses and Address scope](/wiki/spaces/ImgaWiki/pages/1881440257/Image+Addresses+and+Address+scope).