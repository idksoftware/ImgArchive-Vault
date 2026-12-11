# The Software suite

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/2673410051/The+Software+suite>

* * *

ImgArchive contains a suite of command-line and Windows support applications. The command-line applications provide the core archive functions. The Windows applications provide graphical wrappers around those tools for common setup, administration and workflow tasks.

## Application structure

The command-line tools form the portable core of ImgArchive. The Windows GUI applications call or wrap the command-line tools. This design keeps ImgArchive independent of a single graphical interface. It also allows other operating systems or future interfaces to use the same core archive functions.

## Core command-line applications

These applications provide ImgArchive's core operating functions.

* `iavault.exe` — the primary client. Use it for daily archive tasks: import, checkout, checkin, export and delete.
* `iaadmin.exe` — the administration tool. Use it for configuration, environment initialisation and housekeeping.
* `iarbk.exe` — the remote and cloud backup service. It runs background processes to copy images and metadata to remote or cloud storage.

## Additional command-line tools

These tools support search, maintenance and generated output functions.

* `iafinder` — provides full-text search over text-based metadata.
* `iascrub` — checks and maintains archive integrity. It is used to scrub the archive and identify maintenance issues.
* `iawww` — creates and maintains web galleries from archive content.

## Windows GUI applications

The Windows GUI applications are wrappers around the command-line tools. They make common ImgArchive operations easier to run on Windows.

* **Wizard application** — provides guided setup and configuration.
* **Administration application** — provides a graphical interface for administration tasks.
* **Tray application** — provides Windows system tray integration for status and background activity.
* **Import application** — provides a graphical interface for managing image imports.
* **Properties application** — displays image and archive properties.
* **User space application** — manages user spaces and related user-facing archive areas.