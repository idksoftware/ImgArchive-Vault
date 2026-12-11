# iaadmin - Administrative Housekeeping

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/799375404/iaadmin+-+Administrative+Housekeeping>

* * *

This is the command-line reference for the administrative housekeeping tool **iaadmin** (“iaadmin.exe”).

`iadmin` is a command-line administrator for the ImgArchive system. Administration tasks include creating and initialising archives, managing configuration, preparing backups (cold/archive), validating, syncing and purging archives, managing image-extension lists, and generating administrative reports and templates in various text formats.

## Name

isadmin <sub-command> <options>…

## Synopsis:

isadmin [-q | –quiet] | [ init <options> …] | [ config <options> …] | [ show <options> …] |

[ archive <options> …] | [ sync <options> …] | [ purge <options> …] | [ validate <options> …] |

[ allow <options> …] | [ about <options> …]

The list below details the sub commands **iaadmin** will except as a second argument.

1. [init](/wiki/spaces/ImgaWiki/pages/799375468/INIT+Initialises+the+environment) – Create ImgArchive working environment
2. [config](/wiki/spaces/ImgaWiki/pages/799080632/CONFIG+Configures+the+environment) – Configure ImgArchive parameters
3. [setenv](/wiki/spaces/ImgaWiki/pages/853114881/SETENV+-+Sets+environment+variables) – Configure ImgArchive parameters– Sets ImgArchive environment variables
4. [show](/wiki/spaces/ImgaWiki/pages/799080639/SHOW+Shows+the+configuration) – Show how the system is configured and it's status.
5. [archive](/wiki/spaces/ImgaWiki/pages/799080656/ARCHIVE+-+Archives+the+repositories+to+long+term+storage) – These options control the archive activities.
6. [<u>backup</u>](/wiki/spaces/ImgaWiki/pages/1967751169/BACKUP+-+Cold+Backup+the+repositories+to+long+term+storage) – These options control the backup activities.
7. [sync](/wiki/spaces/ImgaWiki/pages/799375482/SYNC+Synchronises+the+repositories) – This command synchronises the primary archives with there associated backups.
8. [purge](/wiki/spaces/ImgaWiki/pages/799015057/PURGE+Purges+deleted+images+from+archive) – Purges deleted images from archive
9. [validate](/wiki/spaces/ImgaWiki/pages/799375489/VALIDATE+Validates+the+archive+for+correctness) – Validate commands
10. [allow](/wiki/spaces/ImgaWiki/pages/799080687/ALLOW+Which+image+file+extensions+into+the+archive) – Controls which image file extensions are allowed into the archive.
11. [naming](/wiki/spaces/ImgaWiki/pages/1939570695/NAMING+-+File+Naming+Convention) - Controls the renaming of images in the archive.
12. [about](/wiki/spaces/ImgaWiki/pages/799047894/ABOUT+Administrative+configuration+tool) – prints the version information
13. [help](https://idk-solutions.atlassian.net/wiki/pages/resumedraft.action?draftId=799375404) - On Administrative Housekeeping commands

## Description

Supported commands and behavior

* `allow` — manage image extensions via sub-commands:
    * `add <ext,data>`: validates `ExtentionItem` and appends via `SetImageExtentionFile::add()`.
    * `edit <ext,data>`: updates existing entry via `update()`.
    * `delete <ext>`: removes entry via `remove()`.
    * On failure, maps `SetImageExtentionFile::Error` to human return codes and messages.
* `config` — call `IAAdminLib::configure(block, option, value)` to set configuration options.
* `template` — get or update metadata templates:
    * If options list supplied, update user/base template via `IAAdminLib::metadataTemplateUserUpdate` or `metadataTemplateBaseUpdate`.
    * Otherwise call `IAAdminLib::metadataTemplate(isMaster, isCurrent, isAll, outputType, filename)` to export templates.
* `show` — delegates to `ShowCommand` to render metadata/reporting; supports output file and text format mapping. Sets markup language accordingly.
* `archive` / `backup` — cold backup / archive planning:
    * Parses `mediaSize` strings like `12Gb`, `1Tb`, `512Mb` and converts to bytes.
    * Parses date filters using `util_lib::ExifDate`.
    * Calls `IAAdminLib::backup(repos, mediaSizeInt, mediaPath, fromDatePtr, toDatePtr, ampFile, ampPath, outputType, filename)`.
    * If backup planning succeeds, runs `ShowColdBackup` to produce a human/structured output.
* `validate` — map `AppOptions::VerifyOperation`/`VerifyBackups` to `IAAdminLib` enums and call `validate(scope, backups, ...)` and `complete()`. Supports repair/scrub flags.
* `sync` — use `SyncCommand` to validate archive/backup arguments then call `IAAdminLib::sync(archive, backup)` and `complete()`.
* `purge` — call `IAAdminLib::purge()`.
* `wipe` — runs `WipeArchive::wipe(repoOption, outputType, filename)` then `IAAdminLib::complete()`.
* `naming` — calls `IAAdminLib::complete()` (placeholder behavior).
* `about` — `AboutCommand` prints product metadata (name, version).
* `test` — runs `TestArchive` routines (`readingConfigFile`, `testFolders`) for local tests.
* `init` (Create Archive) — when configuration is missing and user requested create/init:
    * `CreateArchive::createArchive(archivePath, workspacePath, masterPath, derivativePath, cataloguePath, wwwPath, users)`.
    * If `users` (all users) is requested, checks admin privileges via `CreateArchive::IsAdmin()`.