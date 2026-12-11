# Archive Management

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/2225406094/Archive+Management>

* * *

### What is **iaadmin.exe**?

`iaadmin.exe` is the ImgArchive **administrative housekeeping tool**.  
Where `iavault.exe` (or `iaarc.exe` in older docs) is used for day‑to‑day user operations (import, checkout, checkin, delete, etc.), `iaadmin.exe` is used less frequently to:

* Set up and configure the ImgArchive environment
* Maintain the vault repositories and their backups
* Validate, repair and purge the archive
* Manage environment variables, allowed file types and naming rules
* Inspect configuration and status

Because it manipulates core configuration and repositories, it is typically run with **administrative privileges**.

See: Administrative Housekeeping Reference  
[Administrative Housekeeping Reference](/wiki/spaces/ImgaWiki/pages/799375404/iaadmin+-+Administrative+Housekeeping)

* * *

### Command form

```java
iaadmin <sub-command> <options>…
```

(Older docs occasionally show `isadmin`, but the tool is `iaadmin.exe`.)

Global options (from the command reference) include things like:

**1** **2**- `-q` / `--quiet` – reduce console output

* `-v` – verbose
* `-l --logginglevel=<Value>` – temporary logging level for this run
* `-n --dry-run` – simulate without making changes (log only)

See: Command Reference  
[Command Reference](/wiki/spaces/ImgaWiki/pages/799047755/Command+Reference)

* * *

### Main **iaadmin** sub‑commands and what they do

From the Administrative Housekeeping Reference and related pages:

1. `init` – Initialise the ImgArchive environment  
    Creates the ImgArchive working environment and base folder structure (archive, workspace, master, derivative, picture, www, etc.) and can set `IMGARCHIVE_HOME`.
    Example syntax (from INIT page):  
    [INIT – Initialises the ImgArchive environment](/wiki/spaces/ImgaWiki/pages/799375468/INIT+Initialises+the+environment)
2. `config` – Configure ImgArchive parameters  
    Edits configuration (preferably instead of hand‑editing the config file). It can update sections such as:
    * General options
    * Logging
    * Network
    * System / application folders (archive, derivative, tools, logs, history, etc.)
    * Master & derivative repository settings
    * Backup configuration (paths, enabled flags)
    * External EXIF tool settings
    See: CONFIG – Configures the ImgArchive environment  
    [CONFIG – Configures the ImgArchive environment](/wiki/spaces/ImgaWiki/pages/799080632/CONFIG+Configures+the+environment)
3. `setenv` – Set ImgArchive environment variables  
    Helps you define and maintain OS‑level environment variables used by ImgArchive (for folders, enabling/disabling features, etc.), both per‑user and system‑wide.
    See: SETENV – Sets environment variables  
    [SETENV - Sets environment variables](/wiki/spaces/ImgaWiki/pages/853114881/SETENV+-+Sets+environment+variables)
4. `show` – Display configuration and status  
    Shows how the system is configured. You can query:
    * `--setting=general | logging | network | folders | master | derivative | backup | exiftool | archive | rename`
    * `--allowed` – which file extensions are allowed into the archive
    * `--env` – environment variables
    * There are dedicated “show” docs for settings, env, allowed, template, cloud backup, etc.
    See:  
    SHOW – Shows the configuration ImgArchive  
    [SHOW – Shows the configuration ImgArchive](/wiki/spaces/ImgaWiki/pages/799080639/SHOW+Shows+the+configuration)
    Iaadmin Show – Settings  
    [Iaadmin Show - Settings](/wiki/spaces/ImgaWiki/pages/1929412615/Iaadmin+Show+-+Settings)
    Iaadmin show – cloud backup  
    [Iaadmin show - cloud backup](/wiki/spaces/ImgaWiki/pages/2257289231/Iaadmin+show+-+cloud+backup)
5. `archive` / `backup` – Archive/backup to long‑term media  
    Controls **cold archiving / backup** of repositories to removable or long‑term storage. Options include:
    * `--media-size=<SizeInGBytes>`
    * `--media-path=<path>`
    * `--from-date=<dd/mm/yyyy>`
    * `--to-date=<dd/mm/yyyy>`
    See:  
    ARCHIVE – Archives the repositories to long term storage  
    [ARCHIVE - Archives the repositories to long term storage](/wiki/spaces/ImgaWiki/pages/799080656/ARCHIVE+-+Archives+the+repositories+to+long+term+storage)
    BACKUP – Cold Backup the repositories to long term storage  
    [BACKUP - Cold Backup the repositories to long term storage](/wiki/spaces/ImgaWiki/pages/1967751169/BACKUP+-+Cold+Backup+the+repositories+to+long+term+storage)
6. `sync` – Synchronise repositories with backups and related areas  
    Brings repository backups fully in step with the primary archive (and can also sync workspace, catalogues, etc.).
    Typical usage:
    ```java
    iaadmin sync --master-with=[backup1|backup2|both] \
                 --derivative-with=[backup1|backup2|both] \
                 --workspace --catalogue --www --force
    ```
    See: SYNC – Synchronises the repositories with the associated backups  
    [SYNC – Synchronises the repositories with the associated backups](/wiki/spaces/ImgaWiki/pages/799375482/SYNC+Synchronises+the+repositories)
7. `purge` – Permanently remove deleted images  
    Clears images that have been marked as deleted from the archive, freeing space.
    Very simple interface (no options):
    ```java
    iaadmin purge
    ```
    See:  
    [PURGE – Purges deleted images from archive](/wiki/spaces/ImgaWiki/pages/799015057/PURGE+Purges+deleted+images+from+archive)
8. `validate` – Validate and optionally repair the archive  
    Checks integrity of the main archives and their backups, optionally repairing damage:
    Key options (summarised from VALIDATE page):
    * `--scope=<master|derivative|workspace|all|main>`
    * `--validate-backup=<1|2|both>`
    * `--validate-main=<yes|no>`
    * `--repair=<yes|no>`
    Example: validate master + both backups and repair if needed.
    See: VALIDATE – Validates the archive for correctness  
    [VALIDATE – Validates the archive for correctness](/wiki/spaces/ImgaWiki/pages/799375489/VALIDATE+Validates+the+archive+for+correctness)
9. `allow` – Control allowed file extensions  
    Controls which image file extensions (e.g. RAW, JPEG, etc.) are permitted into the archive. (The detailed page is referenced in the Administrative Housekeeping Reference list.)
10. `naming` / `rename` – Control image file renaming rules  
    Defines how files are renamed when entering the archive (sequences, dates, readable dates, etc.).
    See: Config – Image file rename  
    [Config - Image file rename](/wiki/spaces/ImgaWiki/pages/2244247558/Config+-+Image+file+rename)
11. `about` – Version information  
    Prints version and build information, with output formats such as plain text, XML, JSON, or HTML.
    See: ABOUT – Administrative configuration tool  
    [ABOUT – Administrative configuration tool](/wiki/spaces/ImgaWiki/pages/799047894/ABOUT+Administrative+configuration+tool)
12. `help` – Help on administrative housekeeping commands  
    Lists available sub‑commands or gives detailed help for a specific one:

```java
    iaadmin help
    iaadmin help init
    iaadmin help config
    ...
```

```java
See: HELP – On Administrative Housekeeping commands  
https://idk-solutions.atlassian.net/wiki/spaces/ImgaWiki/pages/1758822404/HELP+-+On+Administrative+Housekeeping+commands  
```

* * *

### How **iaadmin.exe** fits in the overall toolset

From the general command reference:

* **Administrative housekeeping**: `iaadmin.exe`
* **Client / day‑to‑day archive operations**: `iavault.exe` (or `iaarc.exe` in some docs)
* **Remote backup**: `iarbk.exe`
* **Data scrubbing**: `iascrub.exe`
* **Other utilities**: `iacat.exe`, `iafinder`, etc.

See:

* Command Reference  
    [Command Reference](/wiki/spaces/ImgaWiki/pages/799047755/Command+Reference)
* Administrative Housekeeping Reference  
    [Administrative Housekeeping Reference](/wiki/spaces/ImgaWiki/pages/799375404/iaadmin+-+Administrative+Housekeeping)