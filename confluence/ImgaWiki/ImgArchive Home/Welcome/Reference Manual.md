# Reference Manual

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/799047710/Reference+Manual>

* * *

This is the reference manual for ImgArchive. This includes detailed information on all aspects of the ImgArchive produce.

While the **User Guide** focuses on _how-to workflows, tutorials, and daily tasks_, the **Reference Manual** is designed as a definitive lookup guide for exact syntax, architectural rules, configuration options, and internal behaviors.

* * *

### Key Purposes: What It Is Used For

1. **Looking Up Command Syntax and Options**
    * Documents all core command-line executables, sub-commands, arguments, and switches.
    * Explains global flags (e.g. `--quiet`, `--verbose`, `--dry-run`, `--logginglevel`).
    * Provides the syntax key (required vs. optional parameters, placeholders, repeatable items).
    * Details program exit codes (`0` Success, `1` Warnings, `2` Errors, `3` Fatal) and return code formatting for automation and scripting.
2. **Configuring the System and Environment**
    * Acts as the guide for setting up and fine-tuning ImgArchive via configuration files and `iaadmin.exe config` / `setenv`.
    * Covers settings for repository directories (vault, workspace, pictures, www), logging levels, network parameters, and external tool integration (such as ExifTool and rclone).
3. **Understanding Metadata and Integrity Standards**
    * Documents the metadata structure and property groups (file information, camera EXIF/IPTC, rights, tags, and archive identifiers).
    * Defines how metadata templates work for bulk attribution.
    * Details file verification standards, including UUID generation and checksums (CRC, MD5, SHA-256) used for deduplication and corruption detection.
4. **Underpinning Archive Architecture & Administration**
    * Explains the inner workings and separation between the **Digital Vault**, **Repositories** (Master vs. Derivative), **Workspaces**, and **Backups**.
    * Provides technical details required for administrative tasks: repository initialisation, archive scrubbing, validation, and disaster recovery.

* * *

### Structure of the Reference Manual

The manual is organised into four main reference sections:

| Section | Link | Primary Focus |
| --- | --- | --- |

| Section | Link | Primary Focus |
| --- | --- | --- |
| **Command Reference** | [Command Reference](/wiki/spaces/ImgaWiki/pages/799047755/Command+Reference) | Full documentation of command-line tools: client tools (`iavault`), admin tools (`iaadmin`), backup tools (`iarbk`), search (`iafinder`), and web generation (`iawww`), along with syntax and exit codes. |
| **Configuration Reference** | [Configuration Reference](/wiki/spaces/ImgaWiki/pages/799048696/Configuration+Reference) | Exhaustive reference for configuration parameters, environment variables (`IMGARCHIVE_HOME`), and system options. |
| **Metadata Reference** | [Metadata](/wiki/spaces/ImgaWiki/pages/799376426/Metadata) | Complete specification of how metadata is extracted, templated, stored, and verified with checksums. |
| **The Image Archive** | [The Image Archive](/wiki/spaces/ImgaWiki/pages/799048872/The+Image+Archive) | Architectural details on vault storage structures, volume sets, and repository layouts. |

* * *

### When to Consult It

* **Daily Users & Script Authors:** When needing the exact syntax, flags, or return codes for `iavault` commands (`import`, `checkout`, `checkin`, `get`, `export`, etc.).
* **System Administrators:** When initialising repositories, setting environment variables, scheduling backup routines, or running integrity repairs with `iaadmin` and `iarbk`.
* **Integrators & Developers:** When building wrappers, Windows shell extensions, or automation scripts that consume CLI outputs, logs, or JSON/XML journals.

[Configuration Reference](/wiki/spaces/ImgaWiki/pages/799048696/Configuration+Reference) - This contains a complete configuration reference to the archive.

[Command Reference](/wiki/spaces/ImgaWiki/pages/799047755/Command+Reference) - details the command line tools and a detailed description on the sub commands and how to use them

[Metadata](/wiki/spaces/ImgaWiki/pages/799376426/Metadata) - A reference in how ImgArchive uses metadata.

[The Image Archive](/wiki/spaces/ImgaWiki/pages/799048872/The+Image+Archive) - A complete reference on the Archive.