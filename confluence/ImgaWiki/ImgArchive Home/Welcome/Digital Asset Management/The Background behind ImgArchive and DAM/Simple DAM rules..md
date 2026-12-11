# Simple DAM rules.

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/1926004742/Simple+DAM+rules.>

* * *

This page outlines practical steps for protecting your image archive: preserve originals, keep reliable backups, maintain supporting metadata, and regularly check your storage for errors.

## 1. Do No Harm

Never edit your original media directly. Once an original image has been changed, you cannot reliably return to the untouched file. Always work on a copy, not the only copy of the original.

ImgArchive supports versioning. When you need to make changes, check the image out of the workspace, edit it, and then check it back in. The updated file becomes the current workspace version, while the original remains preserved and untouched in the archive.

Each change creates a new version. If you need to return to the original or to an earlier version, you can check that version back out into the workspace. This keeps the original safeguarded, along with any edited versions that may also represent many hours of work.

## 2. Be Safe With Your Data

Digital images can be created in a fraction of a second, and they can be lost just as quickly. For the best protection, follow the 3-2-1 backup rule. This is standard practice across the IT industry.

* **3 copies:** Keep at least three copies of your data: your primary copy and two backups.
* **2 media types:** Store your copies on two different, physically separate types of media. Your primary copy may be on your computer hard drive, while backups could be on external hard drives, USB flash drives, or cloud storage.
* **1 off-site copy:** Keep one copy of your images off-site. This could be a rotated USB hard drive stored away from the main archive, or a cloud storage service. Check that any cloud service you use preserves RAW image data and metadata without altering your files.

## 3. Back Up Supporting Documents

As part of the digital asset management (DAM) process, create metadata for your images. Metadata is descriptive information about your image files — data about your data. DAM systems rely heavily on metadata because it is essential for searching, retrieving, and managing digital assets.

An archive needs metadata to identify an image or a set of images from search criteria. For example, simply viewing a photo may not tell the system that it belongs to the Walkers wedding. Tagging those photos with `Walkers-wedding` makes that association searchable.

ImgArchive uses the operating system’s file system to store images in an organised file structure. Metadata for each image is also stored in an organised structure, with the option to use an SQLite database.

## 4. Never Use Your Archive as a Backup

An archive is where one copy of each version of an image is stored. It usually contains the original untouched file and may also include final working versions derived from that original. These files may be irreplaceable, and edited versions may represent significant time and effort. If the archive is lost, you need a separate backup to recover it.

ImgArchive can maintain two online backups. This may require space on a second, and possibly a third, hard drive, but the cost of storage is small compared with the cost of losing the archive.

One approach is to keep one backup on a second internal drive and another on a USB hard drive that can be removed from the system each night and stored off-site. For stronger protection, rotate several USB hard drives and connect a different one each day. ImgArchive will update any missing data from the last time each drive was attached, giving you two up-to-date backups plus a set of near-current rotated backups.

### Long-Term Archival Storage of the Archive

One way to safeguard the archive is to periodically create or update an archival copy on Blu-ray. Blu-ray can be a durable data archiving format because the discs are not subject to the same mechanical failures as traditional hard disk drives. Archival-quality Blu-ray discs may also offer a long storage life, with some manufacturers specifying up to 100 years.

ImgArchive makes burning Blu-ray straightforward. Based on the size of the Blu-ray discs you are using, ImgArchive creates a set of volumes, each no larger than the maximum disc capacity. Each volume is numbered as part of the volume set. When recovering the archive, the volumes are read back in the same order to recreate the archive.

## 5. Regularly Check and Update Your Archive

Images in an archive may be accessed only occasionally, but that does not make them any less important. You expect every image to remain accessible and intact. A tidy file directory can be reassuring, but it is not proof that the files are usable. An image file may still be corrupted, or the storage medium itself may be damaged.

ImgArchive will support data scrubbing in the near future. Data scrubbing is an error-correction task that checks archive storage by reading the data and comparing it with stored checksums. If the data has changed, a backup copy can be used to replace the damaged data. This reduces the likelihood that correctable errors will accumulate and become uncorrectable.

Only a few of the currently existing and used file system provide sufficient protection against type of data corruption and is where ImgArchive fills this gap. see [Data Scrubbing](/wiki/spaces/ImgaWiki/pages/1926955037/Data+scrubbing).