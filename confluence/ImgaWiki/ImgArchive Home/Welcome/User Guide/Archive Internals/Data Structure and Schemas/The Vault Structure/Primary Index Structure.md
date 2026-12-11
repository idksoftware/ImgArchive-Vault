# Primary Index Structure

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/2233171980/Primary+Index+Structure>

* * *

These are the primary indexing files that control the Archive's indexing.

The root folder is **pi.** It contains the following folders:

chkout - the check-out and delete status for each image in the archive.

csvdb - the CSV metadata for each image in the archive.

history - the image history for each image in the archive.

imageid - the CRC-to-image-address lookup.

index - the primary index.

metadata - the master metadata for each image in the archive.

metedataIdx - unknown

propidx - the metadata properties index.

sequence - the master sequence list.

# The check-out and delete status for each image in the archive.

# The CSV metadata for each image in the archive.

# The image history for each image in the archive.

# The CRC-to-image-address lookup.

# iThe primary index.

# The master metadata for each image in the archive.

# metedataIdx - unknown

# The metadata properties index.

# The master sequence list.

## Examples of using ImgArchive command-line tools

The examples below show common ImgArchive command-line tasks. Replace the paths, tags, and output locations with values that match your archive.

### Add images to an archive

```bash
imgarchive add /path/to/images --archive /path/to/archive
```

Add all supported images from a folder into the specified archive.

### Add images recursively with a tag

```bash
imgarchive add /path/to/images --archive /path/to/archive --recursive --tag holiday-2026
```

Scan subfolders as well as the top-level folder, and apply a tag to each imported image.

### List images in the archive

```bash
imgarchive list --archive /path/to/archive
```

Display the images currently indexed in the archive.

### Search for images by tag

```bash
imgarchive search --archive /path/to/archive --tag holiday-2026
```

Find images that match a specific tag.

### Export matching images

```bash
imgarchive export --archive /path/to/archive --tag holiday-2026 --output /path/to/export
```

Copy matching images from the archive into an export folder.

### Verify archive integrity

```bash
imgarchive verify --archive /path/to/archive
```

Check the archive index and image references for consistency.