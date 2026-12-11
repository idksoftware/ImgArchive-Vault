# The Backup Workflow

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/1756463141/The+Backup+Workflow>

* * *

Backups are a key part of the workflow because they protect the archive's integrity. Ideally, create at least three copies of each photo: one master and two backups. If one copy is lost, two backups remain. This three‑copy rule is the accepted standard for safety‑critical systems, which use triplicate components so a single failure leaves two operational units. Aircraft systems follow the same principle: losing one system still leaves two. If a system and its backup both fail in flight, the result can be catastrophic. The same principle protects an archive. If the images are not important, fewer backups may be acceptable.

Note: the workspace and picture space are not part of the archive. Images there are not normally included in backups. If the workspace is deleted, retrieve images from the archive using the GET command.

# Backup location

Another consideration is the location of backups. The metaphor “having all one's eggs in one basket” applies: if the entire backup set and the computer holding the archive are lost in a fire or stolen, you lose everything. Keeping a second backup set is prudent. Backups are commonly classified into three types.

* On-site - Backups are stored in the same location as the archive computer.
* Off-site - Backups are stored at a different location from the archive computer.
* Off-line – Backups stored on media such as tapes, DVD or Blu‑Ray for long-term archiving.

## On-site Backups

On-site backups (direct backups) are quickly available after an archive failure and serve as the first line of defence. They are typically hard disks that mirror the main archive and run alongside RAID rather than as part of it. RAID protects the primary archive from hardware failure but cannot prevent accidental data corruption. The direct mirror can be a second internal drive, a USB disk or a network disk; it must be fast enough and available whenever the main archive is accessible.

## Off-site Backups

Off-site (cloud) backups are not as quickly available as local backups. If the primary backup and the computer holding the archive are lost, a secondary backup can rebuild the archive. A cloud backup system can provide this, but it requires an internet connection. Data transmits to a remote drive over the internet, which is much slower than a local hard drive, so transfers occur more slowly than a direct mirror.

## Off-line backups

These backups are not directly available. The archive data resides offline on tapes, CDs or DVDs and must be copied back to the online system before use. They typically outlast hard drives; for example, Blu‑ray can last around 100 years. This is a third‑line backup: slow to recover but used for archiving and final disaster recovery.

# ImgAchive backup support

ImgAchive supports direct and indirect backups during the normal workflow of adding an image to the archive. When an image enters the main archive, it is copied to the direct backup and indirect targets. Offline media is handled separately.

## Direct backups

ImgAchive only needs the destination folder on the hard drive where the mirror will be placed. When a new image is added or changed, the update is copied automatically to the mirror(s). This slows archiving slightly but keeps mirrors up to date in near real time.

## Indirect backups

Indirect mirrors work differently: each has a staging folder that temporarily stores images. ImgAchive copies images into the staging folder and records their locations in the indirect mirror. A second process uses that location data to transfer the images and associated files to the indirect mirror. This buffers the archive copy from slow internet transfers; in Addison, indirect updates resume when the internet is available

## Using Off-line media

ImgAchive supports offline media by creating a set of volumes containing all or part of the archive on a hard disk or other target media with sufficient space. Each volume is slightly smaller than the media's maximum capacity. For example, if a Blu-ray disk holds 50 GB, each volume will be just under 50 GB. When backing up the complete archive, ImgAchive processes images from the archive's creation date to the last modified date and copies them into volumes until it produces a full set, each no larger than the media size. Volumes are numbered sequentially from 1 to the final volume (for example, 1–9). Images within the volume set are ordered by the time they were added to the archive, not by the date they were taken. Each image receives a sequence number when added, and new versions receive new sequence numbers, allowing incremental backups by sequence number.