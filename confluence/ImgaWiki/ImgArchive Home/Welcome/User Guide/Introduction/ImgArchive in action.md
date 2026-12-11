# ImgArchive in action

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/2673311751/ImgArchive+in+action>

* * *

In normal use, ImgArchive provides several operations for managing the archive. These are called workflows.

* **Import:** Bring new images and related metadata into ImgArchive. This workflow typically includes selecting source files, validating formats, capturing or mapping metadata, checking for duplicates, and adding the items to the correct archive location.
* **Export:** Package images and metadata for use outside the archive. Exports may be created for backups, client delivery, publication, migration, or reporting, with options to choose file formats, image sizes, metadata fields, and destination folders.
* **Search:** Locate archived items using keywords, metadata, dates, tags, collections, or other criteria. Search helps users quickly find specific images, review related assets, and narrow results before editing, exporting, or adding items to albums.
* **Metadata Edit:** Update archive records and image details after import. This can include correcting metadata, adding tags or descriptions, changing collection assignments, updating access information, and maintaining consistency across related items.
* **Image Edit:** Modify image content while preserving the integrity of the original archive asset. ImgArchive should support non-destructive editing by requiring users to check out an image before making changes and check it back in when edits are complete. During check-out, the system can lock or reserve the asset, create an editable working copy, record who is making changes, and prevent conflicting edits by other users. The original master image remains unchanged, ensuring that crop, colour correction, retouching, resizing, format conversion, or other adjustments can be reviewed, reverted, or replaced without loss. On check-in, ImgArchive stores the edited version, captures version history and notes, updates related metadata, and makes the new approved version available while retaining previous versions for audit, recovery, and comparison.
* **Generate albums and galleries:** Create curated sets of images for presentation, sharing, review, or publication. Users can select images, arrange their order, add titles or descriptions, and generate albums or galleries based on archive content.
* **Archive maintenance:** Keep the archive accurate, organised, and reliable over time. Maintenance tasks include checking for missing files, repairing metadata issues, removing duplicates, reviewing storage usage, updating indexes, and ensuring backups remain current.