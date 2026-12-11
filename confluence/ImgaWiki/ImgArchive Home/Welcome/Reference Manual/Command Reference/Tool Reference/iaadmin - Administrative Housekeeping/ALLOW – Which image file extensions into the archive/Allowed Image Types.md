# Allowed Image Types

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/1728905229/Allowed+Image+Types>

* * *

The command “allow” controls which image file extensions enter the archive. Digital cameras normally generate JPG files to store images, but they can also produce RAW files with different extensions. For example, Nikon cameras generate RAW files with the extension *.nef (for example, dsc02319.nef). To include these files in the archive, add them with the allow command. By default, ImgArchive allows the following formats:

|     |     |     |
| --- | --- | --- |
| **Extension** | **Type** | **Description** |
| nef | Raw | Nikon |
| nrw | Raw | Nikon |
| dng | Raw | Adobe |
| raw | Raw | Panasonic |
| raf | Raw | Fuji |
| orf | Raw | Olympus |
| srf | Raw | Sony |
| sr2 | Raw | Sony |
| arw | Raw | Sony |
| k25 | Raw | Kodak |
| kdc | Raw | Kodak |
| dcr | Raw | Kodak |
| dcs | Raw | Kodak |
| drf | Raw | Kodak |
| mos | Raw | Leaf |
| pxn | Raw | Logitech |
| crw | Raw | Canon |
| cr2 | Raw | Canon |
| mrw | Raw | Minolta |
| pef | Raw | Pentax |
| ptx | Raw | Pentax |
| mef | Raw | Mamiya |
| 3fr | Raw | Hasselblad |
| fff | Raw | Hasselblad |
| ari | Raw | Arriflex |
| bay | Raw | Casio |
| erf | Raw | Epsom |
| cap | Raw | Phase One |
| iiq | Raw | Phase One |
| eip | Raw | Phase One |
| rwl | Raw | Leica |
| rwz | Raw | Rawzor |
| srw | Raw | Samsung |
| x3f | Raw | Sigma |
| R3D | Raw | RED |
| jpg | Picture | Joint Photographic Experts Group |
| png | Picture | Portable Network Graphic |
| bmp | Picture | BMP file format or bitmap |
| gif | Picture | Graphic Interchange Format |
| tif | Picture | Tag Image File Format |
| tiff | Picture | Tag Image File Format |

**Allowed command**

The `iaadmin allow` command controls which image file extensions ImgArchive will accept when images are scanned or imported into the archive. The allowed list acts as a file-type filter: files with extensions on the list can be added to the archive, and files with extensions not on the list are excluded.

Use this command when you need to support a new camera RAW format or another image format that is not already included in the default list above.

## Allowed command syntax

```bash
iaadmin allow --add=<ext,type,mime,description>
iaadmin allow --edit=<ext,type,mime,description>
iaadmin allow --delete=<ext>
```

The comma-separated values are:

* **ext** — the file extension to manage, without the leading dot. For example, use `nef`, not `.nef`.
* **type** — the image type. Use `Picture` for common web/display formats such as JPG, PNG, GIF, BMP and TIFF, or `Raw` for camera RAW formats such as NEF, CR2 or DNG.
* **mime** — the MIME type for the file format, where known. For example, `image/jpeg` for JPG files.
* **description** — a short description of the format, camera maker or file type.

## Add an extension

Use `--add` to add a new extension to the allowed list. After it has been added, ImgArchive can include files with that extension during scan or import operations.

```bash
iaadmin allow --add=<ext,type,mime,description>
```

Example:

```bash
iaadmin allow --add=heic,Picture,image/heic,High Efficiency Image Container
```

## Edit an extension

Use `--edit` to update an existing entry. This is useful when the extension is already allowed but the type, MIME type or description needs correcting.

```bash
iaadmin allow --edit=<ext,type,mime,description>
```

Example:

```bash
iaadmin allow --edit=jpg,Picture,image/jpeg,Joint Photographic Experts Group
```

## Delete an extension

Use `--delete` to remove an extension from the allowed list. After it has been deleted, files with that extension will be excluded from future scan or import operations unless the extension is added again.

```bash
iaadmin allow --delete=<ext>
```

Example:

```bash
iaadmin allow --delete=heic
```

**Notes**

* Run the command with administrative privileges where required, because it changes archive configuration.
* Keep extension names consistent and normally lower case, unless the application specifically treats an extension differently.
* Deleting an extension prevents future imports of that file type; it does not remove images that are already stored in the archive.