# The Import Work flow

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/800949017/The+Import+Work+flow>

* * *

This explains how images are added to the archive repository. In DAM this is called ingestion. To import images, you must know the files' source folder. The import workflow describes the steps an image from a digital camera must follow to be archived. Several steps are optional, but skipping them can reduce archive function and security.

# The simple work flow

The simple flow of an image taken on a digital camera is:

1. The image is created on the camera’s sensor when the photographer presses the shutter.
2. The camera saves it to its memory card.
3. You connect the camera or its memory card to the computer.
4. Archiving software reads the memory card and stores the images in the archive.

That’s all. By default, ImgArchive reads the memory card from the specified location, processes images with its default settings and adds them to the archive.

The source can be a camera connected by USB, a folder of images, or a folder on the computer’s hard drive. By default, iaarc.exe runs in the current folder. For example, if cmd.exe is open in “My Pictures”, all images in “My Pictures” will be imported.

## Inputs to the Import

When the photographer presses the shutter, the sensor captures the image and stores it in the camera’s internal memory. The camera then processes the image (for example, creates a JPG and adds EXIF data) before writing one or more files to the memory card.

This may be a single RAW file, a RAW+JPG pair, or a single JPG, depending on camera settings. A RAW+JPG pair often works best: it keeps an unprocessed RAW file and provides a widely compatible JPG that most photo tools can read. If you do not plan extensive editing, choose JPG. If your camera lacks RAW+JPG and you need a lossless format, choose RAW; you must then generate a viewable JPG from the RAW so standard file or web browsers can display the image. This conversion is normally part of the workflow.

These files are the camera’s final output. Most cameras store images in a folder named DCIM (Digital Camera Images). Nearly all manufacturers follow the DCF specification, which defines directory structure, file naming, character set, file formats and metadata. DCF file formats conform to the EXIF specification, though DCF also permits other formats.

Most JPG files include EXIF metadata. RAW files may include EXIF, but manufacturers sometimes use proprietary RAW formats that require specific readers.

The next step is to transfer these files to the computer that will store the archive permanently.

You can transfer images by removing the memory card and using a card reader, connecting the camera by cable, or connecting wirelessly. Typically the computer shows the images as a folder of files. Copy these images into a folder on your computer. This copy folder is the target folder. ImgArchive uses the target folder as the source for new images and can optionally search all subfolders for images.

# The two stage work flow

Importing images can be a one or two-part process. First, identify which images to import. Second, import them into the archive. In the simple workflow, ImgArchive does both automatically, but you can split the process using a journal file.

This lets you reject images early—for example, if an image is out of focus or badly overexposed.

### The Import Journal file

The file lists the images you wish to import. You generate it by scanning folders that contain the images. You can edit the file to add or remove images before importing.

#### Using the journal file

Pass the journal file's path to the import command on the command line.

These values are required but can be obtained from environment variables or set in the main configuration file.

If the source folder is not in the configuration file, the archive uses the current directory. If the archive folder is not set, the system default is used. For example, on Windows the archive will be placed in the default folder.

# **ImgArchive Import Work flow**

This is the workflow ImgArchive follows when importing images into the ImgArchive environment.

* Stage 1: Read image files to be processed
* Stage 2: Process image files in the source location
* Stage 3: Archive images
* Stage 4: Export to workspace images (optional)
* Stage 5: Export to Pictures (optional)
* Stage 6: Generate Web view (optional)
* Stage 7: Validating images
* Stage 8: Staging image for cloud backup (optional)
* Stage 9: Copy new and updated History and Journal files into the User space.

The following section explains in detail each of these steps:

## Reading Image files to be processes

Reading image files means reading and identifying valid images. Reading Image files can be a two-part process. First, identify which images to import. Second, import them into the archive. In the simple workflow using just the [Import Command](/wiki/spaces/ImgaWiki/pages/801079458/IMPORT+import+new+images+to+the+archive.), ImgArchive does both automatically, but you can split the process using a journal file.

This lets you reject images early—for example, if an image is out of focus or badly overexposed.

Use the [Scanning Command](/wiki/spaces/ImgaWiki/pages/1712979969/SCAN+-+Scan+the+file+system+for+images+that+can+be+imported+into+the+archive) to create an **import journal.** Use that journal with the [Import Command](/wiki/spaces/ImgaWiki/pages/801079458/IMPORT+import+new+images+to+the+archive.) to continue importing the image files contained in the journal file.

### 1. Scanning the source location

ImgArchive scans the specified source folder (or the current directory by default). This can be a connected camera via USB, a memory card reader, or any folder on the computer. It can optionally recurse into subfolders.

### 2. Checking file extensions

Each file found is checked against a **configured list of supported image formats**. ImgArchive supports both:

* **RAW formats** — unprocessed sensor data, often proprietary to the camera manufacturer (e.g. `.nef`, `.cr2`)
* **Picture formats** — widely compatible standards such as JPG, TIFF, PNG, BMP

Files whose extensions are not on the supported list are **rejected**, and the rejection reason is recorded in the import journal. Allowed extensions are identified

### 2. Creating the import journal

As files are scanned and evaluated, ImgArchive creates an **import journal file** — a written record of every candidate image found, including any rejections. This journal can be reviewed and edited before the actual import begins, allowing you to remove out-of-focus or unwanted shots before they enter the archive.

### The journal file

The file lists the images you wish to import. You generate it by scanning folders that contain the images. You can edit the file to add or remove images before importing.

#### Using the journal file

Pass the journal file's path to the import command on the command line.

These values are required but can be obtained from environment variables or set in the main configuration file.

If the source folder is not in the configuration file, the archive uses the current directory. If the archive folder is not set, the system default is used. For example, on Windows the archive will be placed in the default folder

Once this identification stage is complete, the second stage — actually copying, renaming, hashing, and archiving the images — can proceed.

## Processing Image files in the source location

refers to the work ImgArchive does on image files _before_ they are moved into the archive. This happens after the scanning/journal stage has identified which files to import. The processing steps typically include:

* **Format validation** — confirming each file is a valid, readable image (not just checking the extension, but verifying the file structure)
* **Metadata extraction** — reading EXIF data embedded in the file (camera model, capture date/time, GPS coordinates, exposure settings, etc.)
* **Hash computation** — calculating integrity hashes (e.g. CRC, MD5, SHA-1, SHA-256) on the source file _before_ it is copied, so the copy can later be verified against the original
* **UUID/identifier assignment** — generating a unique identifier for the image that will follow it through the archive lifecycle
* **RAW-to-JPG conversion** (if needed) — if the source is a RAW file without an accompanying JPG, a viewable JPG may be generated at this stage so the image can be displayed in browsers and web views
* **Duplicate detection** — checking whether the image (by hash or identifier) already exists in the archive, to prevent re-importing the same shot

This stage is essentially the _preparation_ phase: the image is still in the source location, but ImgArchive has gathered everything it needs to safely and reliably copy it into the archive in Stage 3.

## Archiving images

**Archiving images** is the core of the import workflow — this is where images are permanently committed to the Digital Vault. Based on the existing documentation in your wiki, here is what this stage covers:

**Archiving images** takes the processed, validated images from the source location and permanently stores them in the archive. The document already outlines the common steps at the bottom of the page:

1. **Copy images** — the source file is copied from the source location into the master archive. This is a copy, not a move, so the original on the camera/source remains intact until explicitly erased.
2. **Rename image file names** — files are renamed according to ImgArchive's naming convention. This replaces the camera-generated name (e.g. `DSC_675455.jpg`) with a consistent, archive-managed filename that avoids clashes between images with the same camera-assigned name taken on different dates.
3. **Copy to master archive** — the renamed image is written to the primary Vault location, where it becomes a protected, managed asset.
4. **Copy to backup one and backup two** — simultaneously, the image is copied to both configured local backup mirrors. ImgArchive supports two direct (on-site) backups that are updated in near real time alongside the master.

At the end of this stage, each image has a UUID, a sequence number, recorded checksums, extracted EXIF metadata, and at least three verified copies — the master plus two backups.

## Export to workspace images

an optional stage that makes archived images available in a working area for editing or processing, without touching the protected vault copies.

**What a workspace is**  
A workspace is a designated folder outside the archive vault where you can freely edit, process, or review images. The master archive and its backups are treated as read-only protected assets; all working copies live in the workspace.

**Auto Getting images**  
_Auto get_ automatically retrieves images from the archive into the workspace without requiring you to manually specify each file. When configured, ImgArchive identifies the images that were just archived (from the current import session) and copies them directly into the workspace folder. This removes the need to run a separate export command after every import — the workspace is populated as a natural continuation of the import workflow.

**Auto Checkout**  
_Auto checkout_ goes one step further than auto get. When an image is checked out, the archive marks it as _in use_ — recording that a working copy exists outside the vault. This serves two purposes:

* **Prevents accidental overwrite** — the archive knows a working copy is in circulation and can warn you if you attempt to re-import or modify the archived original while the checkout is active
* **Audit trail** — the checkout record shows which images are currently being worked on, by whom, and when the checkout occurred

Once editing is complete, the image is checked back in (or the workspace copy is discarded), and the checkout record is cleared.

**Metadata export**  
Metadata export is an step that writes the descriptive and technical information ImgArchive has collected about each image into files that can be used outside the archive. This does not export or change the protected image files themselves; it exports the information about them.

The exported metadata may include EXIF fields from the camera, ImgArchive-assigned values such as UUIDs and sequence numbers, capture dates, filenames, archive paths, checksums, titles, keywords, captions, ratings, GPS coordinates, and any other fields enabled in the configuration.

This is useful when other tools need to search, catalogue, publish, or audit the archive without reading the vault directly. For example, exported metadata can be used to build web galleries, feed a catalogue or DAM system, create reports, or preserve a portable record of the archive contents.

Because metadata export uses information already recorded during import and processing, it can normally be regenerated whenever the archive records change. The exported files should be treated as derivatives: they reflect the archive state at the time of export, but the archive remains the authoritative source.

**Day and year metadata**  
Day and year metadata are date-derived values extracted from the image Metadata , usually from

**Typical use cases**

* Preparing images for retouching in Lightroom, Photoshop, or similar tools
* Handing images off for review or selection before web publication
* Feeding images into a batch processing pipeline

## Export to Pictures images

**Export to Pictures** is an optional stage that produces finished, presentation-ready copies of archived images for viewing and sharing — as opposed to the working copies produced in Stage 4.

**What "Export to Pictures" means**  
The Pictures export takes selected images from the vault and copies them to a designated _Pictures_ location — a folder intended for consumption rather than editing. These are the images you share, browse, or publish. The vault originals remain untouched.

**Auto generation of browser-viewable images**  
This is the key optional capability of Stage 5. Not all archived images are directly viewable in a web browser or standard file browser:

* **RAW files** (`.nef`, `.cr2`, etc.) cannot be displayed by browsers or most standard viewers
* **High-resolution JPGs** may be too large for efficient web display

When auto generation is enabled, ImgArchive automatically produces a browser-viewable version of each exported image:

* For **RAW files** — a JPG is generated from the RAW data and written alongside (or instead of) the RAW in the Pictures location
* For **oversized JPGs** — a scaled-down or optimised JPG may be produced to suit web display
* The generated JPG is derived from the archived original but is treated as a _derivative_ — it does not replace or alter the master copy in the vault

**Why this matters**  
Without auto generation, RAW-only archives would require a manual conversion step before any image could be viewed in a browser or fed into Stage 6 (Generate web view). Auto generation makes the pipeline fully automated — images flow from the vault through to web-ready output without manual intervention.

**Relationship to**  
Stage 5 is the natural predecessor to Stage 6 (Generate web view). The browser-viewable images produced here are the inputs that Stage 6 uses to build the Web view. In addition are used to build static HTML galleries, catalogues, and albums using the iawww tool.

## Generate Web view

**Generate Web view** is an optional stage that turns the browser-viewable images produced in Stage 5 into web pages that can be opened in a browser, shared locally, or published to a web server. It does not change the protected master images in the vault. Instead, it uses exported JPG or other web-friendly derivatives to create a presentation layer for browsing the archive.

**What the web view contains**  
The generated web view typically includes static HTML pages, thumbnail images, preview-sized images, and supporting files such as style sheets or navigation data. Depending on configuration, it may create galleries, catalogues, album pages, date-based views, or index pages that make it easier to find and browse images without using the archive tools directly.

**How ImgArchive uses the Pictures output**  
Stage 6 normally depends on the browser-viewable files created during Export to Pictures. RAW files and very large originals are not ideal for direct web display, so ImgArchive works from the generated JPGs or optimised copies. This keeps the web view fast to load while preserving the original archived files untouched in the vault.

**Typical generation steps**

* **Select images** — identify the imported or exported images that should appear in the web view.
* **Create thumbnails** — generate small preview images for gallery and index pages.
* **Create display images** — use web-friendly JPGs or scaled copies suitable for browser viewing.
* **Build HTML pages** — create the gallery, catalogue, album, or index pages that link the images together.
* **Add metadata** — include useful information such as capture date, title, sequence number, camera data, or other selected EXIF fields.
* **Write the web output** — place all generated pages and supporting files in the configured web view folder.

**Why this matters**  
The web view makes the archive easier to browse and share. Users can review images through ordinary browser pages without handling RAW files, or manually creating galleries. Because the output is generated from derivatives, it can be rebuilt whenever the image selection, metadata, or presentation format changes.

## Validating images

**Validating images** is the stage where ImgArchive confirms that every image committed to the archive during Stage 3 is intact, uncorrupted, and correctly stored. It typically involves:

* **Checksum verification** — the hashes computed on the source file (CRC, MD5, SHA-1, SHA-256) are compared against the hashes of the copies in the master archive and both backups. All three must match the original.
* **Copy count confirmation** — verifying that the expected number of copies exist (master + backup one + backup two).
* **File readability** — confirming each archived file can be opened and read as a valid image, not just that the bytes are present.
* **Metadata integrity** — checking that EXIF data and any ImgArchive-assigned metadata (UUID, sequence number, capture date) were correctly written and are retrievable.
* **Journal reconciliation** — cross-referencing the import journal to confirm every image listed as imported is accounted for in the archive.

This stage is what gives the archive its reliability guarantee — it's the proof that the ingest completed without silent data corruption or partial writes.

## Staging image for cloud backup (optional)

**Staging images for cloud backup** is the optional stage where ImgArchive prepares archived images for off-site cloud protection. ImgArchive does not upload the files to the cloud itself at this point. Instead, it copies or places the required images into one or more configured cloud backup staging locations, where an external backup process can find them and upload them to the cloud service.

The system can support up to three separate cloud backup targets. Each target may represent a different cloud provider, account, storage bucket, or synchronised folder. This allows the archive to maintain multiple off-site copies, improving resilience if one provider, account, or backup location becomes unavailable.

Because the upload is handled by an external process, this stage focuses on making the correct files available in the correct staging area. The external cloud backup tool then performs the actual transfer, scheduling, retry handling, bandwidth management, and provider-specific authentication.

## Copy new and updated History and Journal files into the User space

**Copying new and updated History and Journal files into the User space** is the final housekeeping stage of the import workflow. After images have been imported, validated, and optionally prepared for cloud backup, ImgArchive copies the current import records into the User space so the user has an accessible record of what happened during the import.

The **History file** records completed archive activity, such as which images were imported, when the import occurred, where the files were stored, and any identifiers, sequence numbers, checksums, or metadata recorded during the process. The **Journal file** records the import session itself, including the files scanned, files accepted for import, rejected files, rejection reasons, and any processing or validation messages.

During this stage, ImgArchive checks whether new History or Journal files were created, or whether existing files were updated during the current run. Any new or changed files are then copied from the working or archive control location into the configured User space. This makes the operational records available outside the protected vault area without requiring the user to browse internal archive folders.

**Why this matters**

* **User visibility** — the user can review what was imported and confirm that expected images were processed.
* **Troubleshooting** — rejected files, validation warnings, duplicate detections, or processing errors can be reviewed after the command has finished.
* **Audit trail** — the copied files provide a readable record of import activity, supporting later checks, reporting, or investigation.
* **Separation from the vault** — users can inspect logs and journals without modifying protected archive files or backup copies.

At the end of this stage, the User space contains the latest available History and Journal information for the import. These files do not replace the archive copies; they are convenience copies that help the user understand, verify, and manage the completed import workflow.

## Footnote

<sup>1</sup> This page describes the ImgArchive import workflow from image ingestion through validation and optional cloud-backup staging. Optional stages may be skipped, but doing so can reduce archive functionality, browser-view generation, and backup resilience.