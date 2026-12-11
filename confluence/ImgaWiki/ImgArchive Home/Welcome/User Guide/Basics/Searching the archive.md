# Searching the archive

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/2673901594/Searching+the+archive>

* * *

## Searching by

Use the archive search tools to narrow results quickly and consistently. The most useful search approaches are by date, filename, and metadata properties.

### Date

Search by date when you know when the item was created, captured, modified, or archived. Use a specific date where possible, or apply a date range to reduce the number of results.

* Use exact dates for known events or publication dates.
* Use date ranges when the exact date is uncertain.
* Check whether the archive uses created date, modified date, upload date, or capture date before comparing results.

### Filename

Search by filename when the naming pattern, project code, asset identifier, or file extension is known. Filename searches are most effective when names follow a consistent convention.

* Search for the full filename if known.
* Use partial terms such as project names, client names, asset IDs, or version numbers.
* Include file extensions, such as `.jpg`, `.pdf`, or `.mp4`, when you need to filter by format.
* Watch for variations in spacing, hyphens, underscores, capitalisation, and version suffixes.

### Metadata properties

Search by metadata properties when you need to find items using descriptive fields rather than the filename alone. Metadata can provide more reliable results, especially when files have been renamed or stored in different locations.

* Use tags, categories, collection names, contributor names, rights information, location, subject, or asset type where available.
* Combine multiple metadata fields to narrow a broad result set.
* Use controlled vocabulary terms if the archive has standard tags or field values.
* Review metadata completeness, as older items may have missing or inconsistent values.

### Combining search methods

For best results, combine search methods rather than relying on a single field. Start broad, then add filters until the results are manageable.

* Begin with a keyword, filename fragment, or date range.
* Add metadata filters such as asset type, collection, owner, or subject.
* Sort or group results by date to identify the most relevant version.
* If too few results appear, remove one filter at a time and try alternate spellings or naming convention.

**Address Scope** is the mechanism used in ImgArchive to identify a single image or a range of images within the archive. Many commands require an address scope argument to specify which images to act on.

An address scope has three parts:

```java
<date-scope>/<filename-scope>.<extension-scope>
```

**Date scope** — identifies the day folder using the format `<year>-<month>-<day>`. For example, `2025-05-11` selects all images stored under that date.

**Filename scope** — identifies the image file by name, without the extension. For example, `DSC89678`.

**Extension scope** — identifies the file type. For example, `nef` or `jpg`.

A fully qualified single-image address scope looks like this:

```java
2025-05-11/DSC89678.nef
```

* * *

**Wildcards** extend the scope to cover ranges of images. The asterisk (`*`) matches any value in a given part of the scope:

| Scope | Meaning |
| --- | --- |
| `*-*-*/*.*` | All images in the archive |
| `2022-01-*/*.*` | All images from January 2022 |
| `2025-05-11/*.*` | All images stored on 11 May 2025 |
| `2025-05-11/*.nef` | All NEF files stored on 11 May 2025 |