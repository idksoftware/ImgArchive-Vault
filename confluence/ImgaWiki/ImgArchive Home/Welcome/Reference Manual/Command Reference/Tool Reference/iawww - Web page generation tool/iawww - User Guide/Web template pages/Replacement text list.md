# Replacement text list

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/2639986691/Replacement+text+list>

* * *

## Introduction

Metadata tags are placeholders used in HTML template pages to insert file, image and content metadata automatically. They let a template include values such as the stored file name, original name, checksum, capture date, dimensions, copyright details or keywords without hard-coding those values into the page.

Each tag uses the format `<iaTagNameia>`, for example `<iaFilenameia>`. When the template page is exported or rendered, the tag is replaced with the matching metadata value for the current item.

Use tags exactly as shown in the reference table, including the opening `<ia` and closing `ia>` parts. Tag names are case-sensitive, and unknown or unavailable metadata may be left blank or unchanged depending on the export process.

## HTML template example

The following example shows how metadata tags can be included in a simple HTML template page. When the page is rendered or exported, each tag is replaced with the matching metadata value for the current item.

```html
<!doctype html>
<html>
  <head>
    <title><iaFilenameia></title>
  </head>
  <body>
    <h1><iaFilenameia></h1>
    <p>Captured: <iaCaptureDateia></p>
    <p>SHA-256: <iaSha256ia></p>
  </body>
</html>
```

## Example output

This representative output shows how the example template might render after metadata values are substituted. If metadata is missing for an item, the corresponding value may be blank.

```html
<!doctype html>
<html>
  <head>
    <title>IMG_0421.CR3</title>
  </head>
  <body>
    <h1>IMG_0421.CR3</h1>
    <p>Captured: 2024-06-18 14:37:09</p>
    <p>SHA-256: 9f2c4a7b1d8e6f03c5b9a4e7d2f8c1a0b6e3d9f5a7c2e1b8d4f0a6c9e3b5d7f1</p>
  </body>
</html>
```

## Image Metadate Tag reference

This section lists the supported image metadata replacement tags for use in HTML template pages. Use it as a quick reference when adding dynamic values to a template so each rendered or exported item can show its own file, image, and descriptive metadata.

* **Format:** tags use `<iaTagNameia>`, for example `<iaFilenameia>`.
* **Where used:** add tags directly inside HTML template pages.
* **Replacement:** values are substituted when the template is rendered or exported for each item.
* **Accuracy:** tag names are case-sensitive; missing or unavailable metadata may render as blank or remain unchanged.

| Tag name | Template tag | Description |
| --- | --- | --- |
| SequenceId | `<iaSequenceIdia>` | Import sequence number |
| DatabaseId | `<iaDatabaseIdia>` | Internal database identifier |
| Sha256 | `<iaSha256ia>` | SHA-256 checksum |
| Crc | `<iaCrcia>` | CRC checksum |
| Filename | `<iaFilenameia>` | Stored file name |
| OriginalName | `<iaOriginalNameia>` | Original file name |
| Uuid | `<iaUuidia>` | Unique identifier |
| Description | `<iaDescriptionia>` | User description text |
| Aperture | `<iaApertureia>` | EXIF aperture f-number |
| CaptureDate | `<iaCaptureDateia>` | Image capture date |
| ColorSpace | `<iaColorSpaceia>` | Image colour space |
| Compression | `<iaCompressionia>` | Compression method |
| Copyright | `<iaCopyrightia>` | Copyright notice |
| CopyrightUrl | `<iaCopyrightUrlia>` | Copyright information URL |
| DateAdded | `<iaDateAddedia>` | Library import date |
| DateCreate | `<iaDateCreateia>` | File creation date |
| DateModified | `<iaDateModifiedia>` | Last modification date |
| WhiteBalance | `<iaWhiteBalanceia>` | White balance setting |
| DigitalZoom | `<iaDigitalZoomia>` | Digital zoom ratio |
| ExifVersion | `<iaExifVersionia>` | EXIF metadata version |
| ExposureBias | `<iaExposureBiasia>` | Exposure compensation value |
| ExposureProgram | `<iaExposureProgramia>` | Camera exposure program |
| ExposureTime | `<iaExposureTimeia>` | Shutter exposure time |
| Filepath | `<iaFilepathia>` | Full file path |
| FileSize | `<iaFileSizeia>` | File size |
| Flash | `<iaFlashia>` | Flash firing status |
| FocalLength | `<iaFocalLengthia>` | Lens focal length |
| GpsTimeStamp | `<iaGpsTimeStampia>` | GPS timestamp |
| Height | `<iaHeightia>` | Image height in pixels |
| IsoSpeedRating | `<iaIsoSpeedRatingia>` | ISO sensitivity rating |
| Label | `<iaLabelia>` | User label text |
| Latitude | `<iaLatitudeia>` | GPS latitude coordinate |
| LightSource | `<iaLightSourceia>` | Light source type |
| Longitude | `<iaLongitudeia>` | GPS longitude coordinate |
| Maker | `<iaMakeria>` | Camera manufacturer |
| LensID | `<iaLensIDia>` | Lens identifier |
| LensSpec | `<iaLensSpecia>` | Lens specification |
| MediaType | `<iaMediaTypeia>` | Media file type |
| MeteringMode | `<iaMeteringModeia>` | Exposure metering mode |
| Model | `<iaModelia>` | Camera model |
| Rating | `<iaRatingia>` | User star rating |
| Resolution | `<iaResolutionia>` | Image resolution |
| SampleColor | `<iaSampleColoria>` | Sample colour value |
| SensingMethod | `<iaSensingMethodia>` | Sensor sensing method |
| Software | `<iaSoftwareia>` | Capture software name |
| SourceUrl | `<iaSourceUrlia>` | Source web URL |
| UsageRights | `<iaUsageRightsia>` | Usage rights statement |
| ViewRotation | `<iaViewRotationia>` | Display rotation value |
| Width | `<iaWidthia>` | Image width in pixels |
| Keywords | `<iaKeywordsia>` | Keyword list |
| Tags | `<iaTagsia>` | Tag list |
| Headline | `<iaHeadlineia>` | IPTC headline text |
| Category | `<iaCategoryia>` | IPTC category code |
| Source | `<iaSourceia>` | Content source name |
| Instructions | `<iaInstructionsia>` | Editorial instructions |
| Scene | `<iaSceneia>` | Scene classification |
| Creator | `<iaCreatoria>` | Content creator name |
| JobTitle | `<iaJobTitleia>` | Creator job title |
| Address | `<iaAddressia>` | Contact street address |
| City | `<iaCityia>` | Contact city |
| State | `<iaStateia>` | Contact state or region |
| PostalCode | `<iaPostalCodeia>` | Contact postal code |
| Country | `<iaCountryia>` | Contact country |
| Phone | `<iaPhoneia>` | Contact phone number |
| Email | `<iaEmailia>` | Contact email address |
| Website | `<iaWebsiteia>` | Contact website URL |
| Title | `<iaTitleia>` | Content title |
| Subject | `<iaSubjectia>` | Content subject |
| RatingPercent | `<iaRatingPercentia>` | Rating percentage value |
| Comment | `<iaCommentia>` | User comment text |
| Author | `<iaAuthoria>` | Author name |
| SubsetTimeOriginal | `<iaSubsetTimeOriginalia>` | Original subsecond time |
| XResolution | `<iaXResolutionia>` | Horizontal resolution |
| YResolution | `<iaYResolutionia>` | Vertical resolution |
| ResolutionUnit | `<iaResolutionUnitia>` | Resolution measurement unit |
| SubjectDistance | `<iaSubjectDistanceia>` | Distance to subject |
| FocalLenghtIn35mm | `<iaFocalLenghtIn35mmia>` | Focal length in 35mm equivalent |
| WhitesBalance | `<iaWhitesBalanceia>` | White balance setting |
| SceneCaptureType | `<iaSceneCaptureTypeia>` | Scene capture type |
| Contrast | `<iaContrastia>` | Contrast setting |
| Saturation | `<iaSaturationia>` | Saturation setting |
| Sharpness | `<iaSharpnessia>` | Sharpness setting |
| BrightnessValue | `<iaBrightnessValueia>` | Brightness value |
| SubjectDistanceRange | `<iaSubjectDistanceRangeia>` | Subject distance range |
| MaxAperture | `<iaMaxApertureia>` | Maximum aperture value |
| BitsPerSample | `<iaBitsPerSampleia>` | Bits per sample |
| CompressedBitsPerPixel | `<iaCompressedBitsPerPixelia>` | Compressed bits per pixel |
| FlashEnergy | `<iaFlashEnergyia>` | Flash energy value |
| PhotometricInterpretation | `<iaPhotometricInterpretationia>` | Pixel colour interpretation |
| LensFStopMin | `<iaLensFStopMinia>` | Minimum lens f-stop |
| LensFStopMax | `<iaLensFStopMaxia>` | Maximum lens f-stop |
| LensFocalLengthMin | `<iaLensFocalLengthMinia>` | Minimum lens focal length |
| LensFocalLengthMax | `<iaLensFocalLengthMaxia>` | Maximum lens focal length |
| LensFocalPlaneXResolution | `<iaLensFocalPlaneXResolutionia>` | Focal plane X resolution |
| LensFocalPlaneYResolution | `<iaLensFocalPlaneYResolutionia>` | Focal plane Y resolution |
| LensFocalPlaneResolutionUnit | `<iaLensFocalPlaneResolutionUnitia>` | Focal plane resolution unit |
| Location | `<iaLocationia>` | Location description |
| Version | `<iaVersionia>` | Metadata version number |
| EditorSoftware | `<iaEditorSoftwareia>` | Editing software name |