# ALLOW – Which image file extensions into the archive

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/799080687/ALLOW+Which+image+file+extensions+into+the+archive>

* * *

# Name

  
isadmin allow <options>

## Synopsis

  
isadmin allow [-q | –quiet][ –add=<ext,type,mine,description>] | [ –delete=<ext>] |

[ –edit=<ext,type,mine,description>]

The comma-separated values must follow this format:

* ext — the image file extension to include in the archive
* type — image type. Must be one of:  
    type = [Picture | Raw].  
    picture — a web-native image (for example: jpg, gif, bmp, png).  
    raw — a RAW image format (for example: nef for Nikon RAW).
* MIME type
* A brief description of the image type

## Description

  
The command “allow” controls which image file extensions enter the archive. Digital cameras normally generate JPG files to store images. Cameras can also produce RAW files with different extensions. For example, Nikon cameras create RAW files with the *.nef extension, e.g. dsc02319.nef. To include these files in the archive, use the allow command.

## Options

The options for `isadmin allow` are grouped by the action they perform. Use one of the following options to add a new permitted image extension, remove an existing extension, or update the details for an extension that is already configured.

### Add

Adds a file extension to the file type filter so that files with that extension can be included in the archive. Use this option when you want the archive to accept a new image format, such as a camera RAW format or a web image format.

**Syntax:** `--add=<ext,type,mime,description>`

* `ext` — the file extension to allow, without the leading dot.
* `type` — the image type. Use `Picture` for standard image formats such as JPG, GIF, BMP or PNG, or `Raw` for RAW camera formats such as NEF.
* `mime` — the MIME type associated with the extension.
* `description` — a short description of the file type.

**Example:**

```java
isadmin allow --add=nef,Raw,image/x-nikon-nef,Nikon RAW image
```

This example allows Nikon `.nef` RAW image files to be added to the archive.

### Delete

Removes a file extension from the file type filter so that files with that extension are excluded from the archive. Use this option when an image format should no longer be accepted.

**Syntax:** `--delete=<ext>`

* `ext` — the file extension to remove from the allow list, without the leading dot.

**Example:**

```java
isadmin allow --delete=nef
```

This example removes the `.nef` extension from the allowed file types, so NEF files will no longer be added to the archive.

### Edit

Updates the stored details for an existing file extension. Use this option when the extension should remain allowed, but its type, MIME type, or description needs to be corrected or expanded.

**Syntax:** `--edit=<ext,type,mime,description>`

* `ext` — the existing file extension to update, without the leading dot.
* `type` — the updated image type, either `Picture` or `Raw`.
* `mime` — the updated MIME type.
* `description` — the updated description of the file type.

**Example:**

```java
isadmin allow --edit=jpg,Picture,image/jpeg,JPEG image file
```

This example updates the details for the `.jpg` extension while keeping JPG files allowed in the archive.

To list the allowed image extensions, use the [Show Command](/wiki/spaces/ImgaWiki/pages/800948468/SHOW+Show+details). This displays the file types configured to enter the archive so you can review them before adding, deleting, or editing entries.

**Syntax:** `isadmin show allow`

**Example:**

```java
isadmin show allow
```

This example displays the current allow list, including the extension, image type, MIME type, and description for each allowed image file type.

## Returns