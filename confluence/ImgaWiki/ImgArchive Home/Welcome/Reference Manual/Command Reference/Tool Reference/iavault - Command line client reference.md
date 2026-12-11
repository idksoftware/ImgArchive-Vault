# iavault - Command line client reference

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/801079434/iavault+-+Command+line+client+reference>

* * *

The command application “iaarch.exe” is the primary command-line client interface to ImgArchive. This interface is used to manage the control of images going in and out of the archive software. It has a rich set of subcommands that “add/import” images to the archive and “export” images out of the archive, In addition manages the controlled modification of images using the “check-in/check-out” command set.  
Note:  
The administration of the archive is carried out by the iaadmin command-line  
interface.

Each sub-command will have a set of arguments used to control the sub-command in its behaviour. these are detailed in each of the sub-command sections. In addition, A number of sub-commands contain common arguments that have the same meaning across the application. see [common arguments](https://idk-solutions.atlassian.net/wiki/spaces/ImgaWiki/pages/1916370965).

These are common ImgArchive commands used in various situations-

1. [IMPORT](/wiki/spaces/ImgaWiki/pages/801079458/IMPORT+import+new+images+to+the+archive.) – import new images to the archive.
2. [CHECKOUT](/wiki/spaces/ImgaWiki/pages/799048085/CHECKOUT+Checkout+images+from+archive+to+workspace) – Checkout images from archive to workspace.
3. [CHECKIN](/wiki/spaces/ImgaWiki/pages/800948382/CHECKIN+Checkin+images+from+workspace+into+the+archive) – Checkin images from workspace into the archive.
4. [UNCHECKOUT](/wiki/spaces/ImgaWiki/pages/801079485/UNCHECKOUT+Un-checkout+images+from+workspace+into+the+archive) – Un-checkout images from workspace into the archive.
5. [GET](/wiki/spaces/ImgaWiki/pages/799375762/GET+Get+images+from+archive+to+User+Spaces) – Get images from archive to workspace.
6. [DELETE](/wiki/spaces/ImgaWiki/pages/800948400/DELETE+Delete+images+in+the+archive) – Delete images in the archive.
7. [UNDELETE](/wiki/spaces/ImgaWiki/pages/799048109/UNDELETE+Undelete+images+in+the+archive) – Undelete images in the archive.
8. [EXPORT](/wiki/spaces/ImgaWiki/pages/800948410/EXPORT+Export+images+from+archive+into+a+destination+folder) – Export images from archive into a destination folder.
9. [PROP](/wiki/spaces/ImgaWiki/pages/801079492/PROP+Manage+image+properties) – Manage image properties
10. [METADATA](/wiki/spaces/ImgaWiki/pages/799375791/METADATA+Show+Metadata+properties) – Show Metadata properties
11. [TEMPLATE](/wiki/spaces/ImgaWiki/pages/800948454/TEMPLATE+Manage+metadata+templates) – Manage metadata template
12. [STATUS](/wiki/spaces/ImgaWiki/pages/801079509/STATUS+shows+the+check+in+out+status+for+the+images+selected) – Show check in/out status
13. [HISTORY](/wiki/spaces/ImgaWiki/pages/800948461/HISTORY+Shows+the+check-in+status+history+for+the+archive) – Shows the check-in status history for the archive
14. [JOURNAL](https://idk-solutions.atlassian.net/wiki/pages/resumedraft.action?draftId=1764229155) - Displays the contents of a journal
15. [SHOW](/wiki/spaces/ImgaWiki/pages/800948468/SHOW+Show+details) – Show details
16. [LOG](/wiki/spaces/ImgaWiki/pages/799375818/LOG+Show+logs) – Show logs
17. [SCAN](/wiki/spaces/ImgaWiki/pages/1712979969/SCAN+-+Scan+the+file+system+for+images+that+can+be+imported+into+the+archive) - Scan the file system for images that can be imported into the archive
18. SEARCH - Indexing and searching the photo metadata
19. [ABOUT](/wiki/spaces/ImgaWiki/pages/799375828/ABOUT+prints+this+version+information) – prints this version information
20. [HELP](/wiki/spaces/ImgaWiki/pages/1758396422/HELP+-+On+ImgArchive+client.) - On ImgArchive client.

## NAME

  
iavault - Image vault client for the ImgArchive system

## ![content.emoticon.page](/wiki/s/807067909/6452/18f576f22ddeb100c73f4f9a4dc5e40b0d660db8/_/images/icons/emoticons/72/1f4c3.png) SYNOPSIS

| **Usage** | **Syntax** |
| --- | --- |
| SYNOPSIS | iavault <command> [options] [arguments] |

## DESCRIPTION  

iavault provides a command-line interface to the ImgArchive vault. Use it to control images entering and leaving the archive. Commands include adding or importing images, exporting images, and managing controlled modifications via check-in and check-out.

```java
Note: The administration of the archive is carried out by the "iaadmin" 
command-line interface.
```

## 🔧 COMMANDS

### scan

Scan for new images in the file system.

`iavault scan [--source-path=<path>] [--format-type=<output format>] [--file=<journal file path>]`

### import

Import new images to the archive.

`iavault import [--source-path=<path>] [--scanfile=<path>] [--comment=<comment text>] [--lightroom=<On|Off>]`

### checkout

Check out images from archive to workspace.

`iavault checkout [--target-path=<path>] [--comment=<comment text>] [--scope=<scope-address>] [--force=<yes|No>] [--version=<version-num>]`

### checkin

Check in images from workspace to archive.

`iavault checkin [--target-path=<path>] [--logging-level=<level>] [--comment=<comment text>] [--scope=<scope-address>] [--force=<yes|No>] [--version=<version-num>]`

### uncheckout

Un-check out images from workspace.

`iavault uncheckout [--logging-level=<level>] [--comment=<comment text>] [--scope=<scope-address>] [--force=<yes|No>] [--version=<version-num>]`

### get

Get images from archive to workspace.

`iavault get [--logging-level=<level>] [--comment=<comment text>] [--scope=<scope-address>] [--force=<yes|No>] [--version=<version-num>]`

### delete

Delete images in the archive.

`iavault delete [--logging-level=<level>] [--comment=<comment text>] [--scope=<scope-address>] [--version=<version-num>]`

### undelete

Undelete images in the archive.

`iavault undelete [--logging-level=<level>] [--comment=<comment text>] [--scope=<scope-address>] [--version=<version-num>]`

### export

Export images from archive into a destination folder.

`iavault export [--target-path=<path>] [--logging-level=<level>] [--comment=<comment text>] [--scope=<scope-address>] [--force=<yes|No>] [--version=<version-num>]`

### prop

Manage image properties.

`iavault prop [--logging-level=<level>] [--scope=<scope-address>] [--set=<property:value>]`

### metadata

Show metadata properties.

`iavault metadata [--format-type=<type>] [--comment=<comment text>] [--scope=<scope-address>] [--master=<yes|No>]`

### template

Manage metadata template.

`iavault template [--current=<yes|no>] [--logging-level=<level>] [--comment=<comment text>] [--scope=<scope-address>] [--force=<yes|No>]`

### status

Show check in/out status.

`iavault status [--logging-level=<level>] [--current=<yes|no>] [--comment=<comment text>] [--scope=<scope-address>] [--force=<yes|No>]`

### history

Show check in/out status history for the archive.

`iavault history [--logging-level=<level>] [--current=<yes|no>] [--comment=<comment text>] [--scope=<scope-address>] [--force=<yes|No>]`

### show

Show details.

`iavault show [--history=<image-address>]`

### log

Show logs.

`iavault log [--image=<image-address>]`

### journal

Show journals.

`iavault journal [--image=<image-address>]`

### search

Search for images in the archive.

`iavault search [options]`

### user

Manage user spaces.

`iavault user [options]`

### about

Print version information.

`iavault about [--out] [--file]`

The following block preserves original formatting for multi-line command details.

## ![content.emoticon.cog](/wiki/s/807067909/6452/18f576f22ddeb100c73f4f9a4dc5e40b0d660db8/_/images/icons/emoticons/72/2699.png) OPTIONS

| **Option** | **Meaning / Details** |
| --- | --- |
| -p, --source-path=<path> | Source path of the images |
| -d, --dist-path=<path> | Destination path |
| -a, --scope=<scope-address> | Address scope |
| -c, --comment=<text> | Comment text |
| -v, --version=<num> | Version number |
| -F, --force | Force operation |
| -Q, --quiet | Quiet output mode |
| -S, --silent | Silent output mode |
| -l, --logging-level=<level> | Logging level |
| -w, --where={value,value2,...} | Where condition |
| -R, --repo=<type> | Repository template (master or derivative) |
| -e, --events | Generate progress events |
| -P, --scanfile=<path> | Path of scan file |
| -L, --lightroom | Import from Lightroom |
| -T, --level | Level option |
| --sync | Synchronize option |
| --image=<image-address> | Specifies an image address in the form "<date>/<image name>" |
| --format-type=<type> | Text output format: [Human\|xml\|json\|html\|csv] |
| --display=<type> | Display metadata content: [All\|brief\|file\|camera\|hash] |
| --select=<columns> | Select metadata columns: column1, column2, ... |
| --ident=<type> | Show identifiers used in archive: [tags\|keyw\|Cat] |
| --set=<property>=<value> | Set property value |
| --del=<property>=<value> | Delete property value |
| --master=<yes\|no> | Use master template |
| --current=<yes\|no> | Use current settings |
| --file=<path> | Output file path |
| --from-date=<date> | From date |
| --to-date=<date> | To date |
| -n, --name=<name> | Name of the view |

## ℹ️ EXIT CODES

| **Code** | **Meaning** |
| --- | --- |
| 0   | Success |
| 1   | Warnings |
| 2   | Errors |
| 3   | Fatal |