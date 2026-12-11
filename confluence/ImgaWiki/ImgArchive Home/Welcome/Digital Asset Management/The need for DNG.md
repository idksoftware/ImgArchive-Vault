# The need for DNG

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/1735196693/The+need+for+DNG>

* * *

## Why use DNG for RAW archives?

Most camera manufacturers use their own proprietary RAW formats. These formats can vary between manufacturers and even between camera models, and they may change over time. That creates a long-term risk for an archive that needs to preserve images from many different cameras for many years.

Digital Negative (DNG) provides an open, manufacturer-independent alternative. Adobe created DNG to make RAW image preservation more consistent and accessible. The format is openly documented, can be read and written by different tools, and is not restricted by licence requirements.

## ImgArchive support for DNG

ImgArchive can create and archive DNG versions of RAW files by using the `process-raw` hook. ImgArchive calls this hook before adding a RAW image to the archive.

After the hook runs, ImgArchive scans the source directory for any new file with the same base name as the RAW file being archived. For example, if ImgArchive is processing `DSC_1243.nef` and the hook creates `DSC_1243.dng`, ImgArchive adds the DNG file to the archive as a sidecar file for `DSC_1243.nef`.

A typical workflow is:

1. ImgArchive finds a RAW file to archive.
2. ImgArchive runs the `process-raw` hook for that file.
3. The hook converts the RAW file to DNG and writes the DNG file into the same source directory.
4. ImgArchive detects the new DNG file and archives it as a sidecar file.

## Adobe DNG Converter

Adobe DNG Converter is a command-line tool for creating DNG files from proprietary RAW formats. Use the `-e` option to run the converter without opening the options dialog, so it can be used from an automated ImgArchive hook.