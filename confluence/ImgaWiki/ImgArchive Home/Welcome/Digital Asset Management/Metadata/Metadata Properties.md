# Metadata Properties

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/2128150531/Metadata+Properties>

* * *

# Original Image Metadata Reference

This page describes the metadata properties assigned to each original image in the archive. Field names are shown with a short explanation of their purpose and expected content.

## File Information

| Field | Description |
| --- | --- |
| `SequenceId` | Sequence index for the image in the archive. |
| `Filename` | Image file name in the archive. |
| `OriginalName` | Original file name from the source. |
| `Filepath` | Image file path in the archive. |
| `Uuid` | Universally Unique Identifier: a 128-bit value used to uniquely identify the image. |
| `MediaType` | Type of image media, such as JPG or a RAW format. |
| `Sha256` | Secure Hash Algorithm 256-bit fingerprint used to verify and uniquely identify the image file. |
| `Crc` | Cyclic redundancy check value used to detect accidental changes to digital data and validate image integrity. |
| `FileSize` | Size of the image file. |
| `DateCreated` | Date and time the image was created. |
| `DateModified` | Date and time the image was last modified. |
| `DateAdded` | Date and time the image was added to the archive. |
| `Privacy` | Visibility setting for the image, for example Public or Private. |

## Image Description Information

| Field | Description |
| --- | --- |
| `Description` | Description of the image. |
| `Label` | Image label. |
| `Title` | Image title. |
| `Subject` | Subject matter shown in the image. |
| `Rating` | Star rating indicating image quality. |
| `RatingPercent` | Image quality rating expressed as a percentage. |
| `Tags` | Hashtags associated with the image, separated by commas. |
| `Keywords` | Keywords associated with the image, separated by commas. |
| `Version` | Version number or label, such as Original, Version 1, or Version 2. |

## Origin Information

| Field | Description |
| --- | --- |
| `Comment` | Additional comments about the image. |
| `Author` | Author or photographer responsible for creating the image. |
| `CaptureDate` | Date the image was created or captured. |
| `SubSecTimeOriginal` | Sub-second component of the `DateTimeOriginal` EXIF tag, which records when the original image data was generated. |
| `Copyright` | Copyright information attached to the image. |

## Image Technical Information

| Field | Example value | Description |
| --- | --- | --- |
| `Width` | 2288 | Image width in pixels. |
| `Height` | 1712 | Image height in pixels. |
| `ViewRotation` | 1   | Image rotation or orientation value. |
| `BitsPerSample` | 230 | Number of bits per image sample. |
| `XResolution` | 7   | Horizontal resolution value. |
| `YResolution` | 72  | Vertical resolution value. |
| `ResolutionUnit` | inches | Unit used for the X and Y resolution values. |
| `Compression` | 1   | Compression method or encoding value. |

## Camera Information

| Field | Example value | Description |
| --- | --- | --- |
| `Maker` | OLYMPUS CORPORATION | Camera manufacturer. |
| `Model` | C750UZ | Camera model. |
| `ExposureTime` | 10/2500 | Exposure time used when the image was captured. |
| `Aperture` | 3.2 | Aperture value used for the capture. |
| `IsoSpeedRating` | 50  | ISO speed rating. |
| `ExposureBias` | 0   | Exposure compensation value. |
| `ExposureProgram` | Normal program | Exposure programme used by the camera. |
| `SubjectDistance` | 0   | Distance to the subject, where available. |
| `FocalLength` | 20.8 | Lens focal length. |
| `FocalLengthIn35mm` | 0   | 35 mm equivalent focal length. |
| `Flash` | Auto, did not fire | Flash mode and whether the flash fired. |
| `MeteringMode` | Multi-segment | Metering mode used by the camera. |
| `DigitalZoom` | 0   | Digital zoom value. |

## Advanced Photo Information

| Field | Example value | Description |
| --- | --- | --- |
| `LightSource` | Unknown | Light source recorded in the image metadata. |
| `ColorSpace` | sRGB | Colour space used by the image. |
| `WhiteBalance` |     | White balance setting, where available. |
| `SceneCaptureType` | Standard | Scene capture type. |
| `Contrast` | Normal | Contrast setting. |
| `Saturation` | Normal | Saturation setting. |
| `Sharpness` | Normal | Sharpness setting. |
| `BrightnessValue` | 1.60221e-306 | Brightness value recorded in the metadata. |
| `SubjectDistanceRange` |     | Subject distance range, where available. |
| `MaxAperture` | 3.4 | Maximum lens aperture. |
| `CompressedBitsPerPixel` | 3.22651e-307 | Compressed bits per pixel value. |
| `FlashEnergy` | 0   | Flash energy value. |
| `ExifVersion` | Adobe Photoshop CS3 Windows | EXIF version or source application value. |
| `Software` | Adobe Photoshop CS3 Windows | Software used to create or modify the image metadata. |
| `PhotometricInterpretation` | 2   | Photometric interpretation value. |
| `GpsTimeStamp` |     | GPS timestamp, where available. |

## Location Information

| Field | Description |
| --- | --- |
| `Latitude` | Latitude coordinate, where available. |
| `Longitude` | Longitude coordinate, where available. |
| `Location` | Named location associated with the image. |
| `Scene` | Scene or location context associated with the image. |

## IPTC Information

| Field | Description |
| --- | --- |
| `SourceUrl` | Source URL for the image. |
| `UsageRights` | Usage rights for the image. |
| `CopyrightUrl` | URL for copyright information. |
| `Headline` | IPTC headline. |
| `Category` | IPTC category. |
| `Source` | Source of the image. |
| `Instructions` | Special instructions for use of the image. |
| `Creator` | Creator listed in IPTC metadata. |
| `JobTitle` | Creator job title. |
| `Address` | Contact address. |
| `City` | Contact city. |
| `State` | Contact state, region, or county. |
| `PostalCode` | Contact postal code. |
| `Country` | Contact country. |
| `Phone` | Contact phone number. |
| `Email` | Contact email address. |
| `Website` | Contact website. |

  
IPTC Information

  
SourceUrl  
UsageRights  
CopyrightUrl  
Headline  
Category  
Source  
Instructions  
Creator  
JobTitle  
Address  
City  
State  
PostalCode  
Country  
Phone  
Email  
Website