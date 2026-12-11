# Setting IMGARCHIVE_HOME environment variable

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/1804075011/Setting+IMGARCHIVE_HOME+environment+variable>

* * *

# ImgArchive runtime environment location

ImgArchive can determine the location of its runtime environment in two ways: explicitly, by using the `IMGARCHIVE_HOME` environment variable, or implicitly, by searching the standard installation location for the operating system.

`IMGARCHIVE_HOME` points to the ImgArchive application home folder. The main configuration is stored in the `config` folder, in a file named `config.dat`.

Use `IMGARCHIVE_HOME` when you need to override the default location, run ImgArchive from a non-standard installation path, or make the runtime location explicit for scripts and services.

# Standard operating system installation locations

ImgArchive is normally installed in the default location for the operating system. The following sections describe the standard locations used on Windows, macOS, and Linux.

## Windows

On Windows, ImgArchive uses the standard `ProgramData` and `ProgramFiles` environment variables to locate application data and program files. The default ImgArchive data location is:

```bash
%ProgramData%\IDK Software\ImgArchive
```

The default binary location is:

```bash
%ProgramFiles%\IDK Software\ImgArchive\bin
```

## macOS

On macOS, ImgArchive can be installed using the ImgArchive installer package. The installer places ImgArchive in the default macOS locations for application files and supporting data.

If you install ImgArchive in a custom location, set `IMGARCHIVE_HOME` to the ImgArchive home folder.

## Linux

On Linux, install ImgArchive in the standard application location used by your distribution or in another approved system location. If ImgArchive is installed outside the standard location, set `IMGARCHIVE_HOME` to the ImgArchive home folder so the runtime can locate its configuration and data files.

For example:

```bash
export IMGARCHIVE_HOME=/opt/idk-software/imgarchive
```