# Versioning

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/1758756865/Versioning>

* * *

# Versioning and derivative images

This chapter explains how Image Archive manages versioning for derivative images. It defines the key terms, explains when to keep files as versions and when to link them as separate images, and gives practical naming conventions for day-to-day use.

## Key definitions

### Master images

A **master image** is the original image created by the camera. In most workflows this is the RAW file, because it is closest to the data captured by the camera sensor and has had little or no processing applied.

For example, if the camera captures both `IMG_0001.CR2` and `IMG_0001.JPG`, the RAW file is treated as the master. The JPG was generated from the RAW data by the camera, so it is a derivative image.

### Derivative images

A **derivative image** is any file created from a master image or from another derivative. This includes camera-generated JPG files, edited TIFF files, resized copies, black-and-white versions, sharpened versions, or files prepared for web or print use.

### Transformed derivative images

A **transformed derivative** is a version of the master converted into another format. If you shoot RAW plus JPG, the JPG is a transformed derivative of the RAW file. Later, you might also create a TIFF file for editing or printing.

Transformed derivatives can usually live alongside the master because they share the same base filename but use a different file extension, such as `.jpg`, `.tif`, or `.tiff`.

### The image set

An **image set** is the group of files that belong to the same captured image. It normally includes the master file and any derivatives that share the same base filename or are explicitly linked to the master in the archive.

Example image set:

* `IF_20260628_0001.CR2` — master RAW file
* `IF_20260628_0001.JPG` — camera-generated derivative
* `IF_20260628_0001.tif` — edited derivative for print
* `IF_20260628_0001_web.jpg` — derivative prepared for web use

## Handling derivatives in Image Archive

Image Archive handles derivatives in two main ways:

* **Versioning** — each version is kept under the same image entry and image ID.
* **Linking** — the derivative receives a new image ID and is linked back to the original image.

Use versioning when the file is still part of the same master workflow. Use linking when the derivative should be treated as a separate image with its own identity, metadata, or lifecycle.

## Versioning

Versioning keeps the original and its edited versions in the same image directory and under the same image ID. This is the best choice for incremental edits to the same image, such as removing dust spots, retouching blemishes, correcting colour, or sharpening.

Each saved version uses the same base filename as the original, with a version tag added to older files. The newest file normally has no version tag and is treated as the current master for that image entry.

Recommended convention:

* `IF_20260628_0001_v001.CR2` — first archived version, usually the original capture
* `IF_20260628_0001_v002.CR2` — second version, for example after spot removal
* `IF_20260628_0001.CR2` — current master version

### Versioning workflow example

1. Import the original image into the archive.
2. Check the image out for editing and remove dust spots or blemishes.
3. Save the edited file back into the archive. Image Archive keeps the previous file as an older version.
4. Check the image out again for colour correction, retouching, or sharpening.
5. Save the final edit back into the archive. The archive now contains the earlier versions and the latest master.

In this example, the archive contains three versions: the original capture, the spot-cleaned version, and the final corrected master.

### Adding transformed derivative images

When you add a derivative in a different format, keep the same base filename and change only the extension or add a clear purpose tag. This keeps the relationship obvious without creating unnecessary versions.

* `IF_20260628_0001.CR2` — master RAW file
* `IF_20260628_0001.jpg` — camera or standard JPG derivative
* `IF_20260628_0001_print.tif` — print-ready derivative
* `IF_20260628_0001_web.jpg` — web-ready derivative

## Linking

Linking is used when a derivative should become a separate image entry with its own image ID. Image Archive moves the derived file into the new image ID and creates two-way links between the original and the derivative, so the relationship is preserved.

Use linking when the derivative is effectively a new image, for example:

* a heavily cropped image that changes the composition;
* a black-and-white interpretation that should be catalogued separately;
* a composite, panorama, or stitched image made from multiple masters;
* a client delivery file that needs its own metadata, permissions, or retention rules.

Example: `IF_20260628_0001.CR2` remains the original image. A black-and-white derivative is stored as a new image, such as `IF_20260628_0042_bw.tif`, and both image entries link to each other.

## Preserving almost read-only partitions

Image Archive supports almost read-only partitions. When a partition becomes inactive — for example, when files are no longer being added regularly — Image Archive avoids writing unnecessary maintenance files back to that partition.

This approach makes backup management easier. Once a partition is dormant, copies can be made and stored safely with confidence that the files on that partition will not normally change.

To support this, Image Archive stores links from original files to derived files in a separate index rather than writing them into the dormant partition. Links from derived files back to the originals are stored with the derived images, so they become dormant when the new partition becomes dormant.

This convention is described in the following sections:

File prefix This is a prefix that

Tags or Codes should be appended to the filenames to indicate derivative versions of image files Successive versions of the same file—a master file, for instance, or one converted to black and white—should have some kind of tag added to the filename to note the enhancements. This is generally preferable to renaming the entire file. (There are times when you might want to rename a file entirely, though, as discussed in Chapter 8.)

The filename does not have to carry important content information about the file Putting content information in the filename can get complicated, and it takes up valuable character space. However, I do suggest appending format information about the derivative files to the filenames.

A file naming system that incorporates your name can help your clients keep track of your images As discussed below, adding a string (a sequence of letters) in the filename that identifies a file as yours will help your clients remember where it came from.

Metadata pre-sets This commands are in the form of an xml file found in the template folder for the command in question. This can be used to fill-in arguments that are not present in the main command line xml file. An example whould be an Import command where a batch of image are to be processed. A template file with most of the arguments defaulted can be used to create a template of metadata parameters for the batch. Say you had a holiday in Cornwall all the shots were landscape then the Keywords and Tags will be the same for most if not all the batch. The Camera will probably be the same along with a lot of other information that is the same for all the image s in the batch.