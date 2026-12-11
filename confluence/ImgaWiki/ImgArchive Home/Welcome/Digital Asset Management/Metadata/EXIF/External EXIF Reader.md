# External EXIF Reader

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/1731952665/External+EXIF+Reader>

* * *

# Using external EXIF readers with ImgArchive

## Background: JPG, RAW and EXIF

Digital cameras have traditionally saved images as JPG files and embedded camera, lens, exposure, date and location metadata directly in the file as EXIF data. As camera systems evolved, manufacturers introduced proprietary RAW formats. These files often contain richer metadata, but the structure varies by manufacturer and model, so a generic JPG-oriented EXIF reader cannot reliably extract every field.

## ImgArchive built-in EXIF support

ImgArchive includes a built-in EXIF reader for common picture formats such as JPG and other directly supported image files. This is the preferred path when the file format is supported because it is simple, fast and requires no external dependency.

The built-in reader has an intentional limitation: it does not read most proprietary RAW formats. For those files, ImgArchive should delegate metadata extraction to an external EXIF reader.

## When to use an external EXIF reader

Use an external reader, such as ExifTool, when ImgArchive cannot extract metadata itself or when you need manufacturer-specific RAW fields that are not available through the built-in reader.

* RAW formats such as CR2, CR3, NEF, ARW, ORF, RAF, RW2 and DNG variants that contain proprietary metadata.
* Specialist camera, lens, GPS or maker-note fields.
* Batch imports where consistent metadata is required across mixed JPG, RAW and sidecar files.
* Validation or troubleshooting when ImgArchive metadata appears incomplete.

## Recommended workflow

1. Import or scan the image file in ImgArchive.
2. ImgArchive attempts to read metadata using its built-in reader.
3. If the format is unsupported, or if configured to do so, ImgArchive calls the external EXIF reader.
4. The external reader returns structured metadata, ideally as JSON.
5. ImgArchive maps the returned fields into its internal normalised tag schema.
6. Mapped tags are stored against the image and can then be searched, filtered and displayed consistently.

## Mapping external output into ImgArchive tags

External readers expose metadata using their own group names and tag names. ImgArchive converts this output into its own normalised tag format so the same concept has the same tag name regardless of file type or reader.

* **Namespaces:** EXIF, IPTC, XMP, Composite and MakerNotes groups are mapped to ImgArchive namespaces such as `camera`, `capture`, `lens`, `gps`, `file` and `raw`.
* **Tag names:** Reader-specific names are converted to stable ImgArchive names, for example `EXIF:DateTimeOriginal` becomes `capture.dateTimeOriginal`.
* **Data types:** Dates are parsed as date/time values, numbers are stored as numeric values, GPS co-ordinates are normalised to decimal values, and text remains text.
* **Multi-value fields:** Lists such as keywords, subjects or categories are stored as multi-value tags rather than comma-separated text.
* **Unknown tags:** Unrecognised but useful fields can be retained under a raw or vendor namespace so data is not lost, while noisy or unsupported fields can be ignored by configuration.

## Example

Sample external reader output:

```java
{
  "EXIF:Make": "Canon",
  "EXIF:Model": "EOS R5",
  "EXIF:DateTimeOriginal": "2026:06:29 10:15:30",
  "EXIF:ExposureTime": "1/250",
  "EXIF:FNumber": 5.6,
  "EXIF:ISO": 400,
  "EXIF:FocalLength": "70 mm",
  "Composite:GPSLatitude": 51.5074,
  "Composite:GPSLongitude": -0.1278,
  "XMP:Subject": ["wildlife", "summer"]
}
```

Resulting ImgArchive tags:

```java
{
  "camera.make": "Canon",
  "camera.model": "EOS R5",
  "capture.dateTimeOriginal": "2026-06-29T10:15:30",
  "capture.exposureTime": "1/250",
  "capture.aperture": 5.6,
  "capture.iso": 400,
  "lens.focalLengthMm": 70,
  "gps.latitude": 51.5074,
  "gps.longitude": -0.1278,
  "image.keywords": ["wildlife", "summer"]
}
```

## Operational notes

* **Configuration:** Define the external reader command, supported file extensions, timeout, output format and any allow or deny lists for tags.
* **Validation:** Prefer JSON output, validate that expected fields are present, and record the reader version used during extraction.
* **Error handling:** If the external reader fails, ImgArchive should continue the import, log the failure and mark the metadata extraction status for review.
* **Repeatability:** Keep mapping rules versioned so metadata can be reprocessed consistently when the mapping changes.
* **Security:** Treat filenames and reader output as untrusted input, avoid shell interpolation, and run the reader with the minimum required permissions.

## Summary

ImgArchive should use its built-in EXIF reader for supported image formats and an external reader for RAW or specialist metadata. The external output is then normalised into ImgArchive tags, giving users a consistent metadata model across JPG, RAW and other image types.

Using and external EXIF reader and imgArchive