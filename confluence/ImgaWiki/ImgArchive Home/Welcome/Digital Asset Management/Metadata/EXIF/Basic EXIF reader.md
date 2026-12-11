# Basic EXIF reader

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/1732247572/Basic+EXIF+reader>

* * *

## EXIF metadata import

ImgArchive includes a basic internal EXIF reader that runs during image import. When an image is presented for import, ImgArchive attempts to read any EXIF data embedded in the file. If the internal reader can extract the metadata, it checks for the tags listed below.

| Tag | Description/Notes |
| --- | --- |
| Image description | Description embedded in the image metadata. |
| Camera manufacturer's name | Name of the camera manufacturer. |
| Camera model | Model of the camera used. |
| Image orientation | Orientation of the image. |
| Number of bits per component | Number of bits recorded for each component. |
| Software used | Software used to create or modify the file. |
| File change date and time | Date and time the file was changed. |
| Original file date and time | Original date and time, where present. |
| Digitization date and time | Date and time the image was digitised, where present. |
| Sub-second original time | Sub-second time at which the original picture was taken. |
| File copyright information | Copyright information recorded in the file. |
| Short Rating tag used by Windows | Windows short rating tag. |
| Rating tag used by Windows | Windows rating value, recorded as a percentage. |
| Exposure time | Exposure time in seconds. |
| F/stop | Aperture value. |
| ISO speed | ISO speed setting. |
| Shutter speed | Shutter speed, recorded as the reciprocal of exposure time. |
| Exposure bias value | Exposure bias value in EV. |
| Exposure programme | Class of programme used by the camera to set exposure when the picture was taken. |
| Focus distance | Distance to the focus point in metres. |
| Focal length | Focal length of the lens in millimetres. |
| Focal length in 35 mm film | Equivalent focal length in 35 mm film. |
| Flash | Flash information. |
| Metering mode | Metering mode used by the camera. |
| Image width | Image width reported in EXIF data. |
| Image height | Image height reported in EXIF data. |
| Light source | Type of light source. |
| White balance mode | White balance mode set when the image was shot. |
| Digital zoom ratio | Digital zoom ratio when the image was shot. If the numerator of the recorded value is 0, digital zoom was not used. |
| Scene capture type | Type of scene that was shot. It can also record the mode in which the image was shot. This differs from the <SceneType> tag. |
| Contrast | Contrast applied by the camera when the image was shot. |
| Saturation | Saturation applied by the camera when the image was shot. |
| Sharpness | Sharpness applied by the camera when the image was shot. |
| Subject distance | Distance to the subject. |
| Latitude | GPS latitude. |
| Longitude | GPS longitude. |
| Altitude | GPS altitude. |

If an external EXIF reader is installed, ImgArchive also uses it during import. This provides an additional opportunity to read EXIF data that may not be available through the internal reader.