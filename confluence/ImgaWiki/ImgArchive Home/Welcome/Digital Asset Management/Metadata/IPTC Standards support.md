# IPTC Standards support

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/1729527809/IPTC+Standards+support>

* * *

# IPTC Metadata Reference

## Brief background of IPTC metadata

This page summarises the main IPTC metadata fields used to describe, identify, credit and manage image rights. It includes a brief background to IPTC/XMP metadata, a clean field reference grouped by panel, and a starter template for `master_current.tpl`.

**Contents**

* Brief background of IPTC metadata
* IPTC metadata field reference
* `master_current.tpl` template

The IPTC’s older standard for metadata, the Information Interchange Model (IIM), defined a large set of metadata properties. In the early nineties a subset of this IIM was adopted as the well known "IPTC Headers" supported in JPEG, TIFF and PSD files by Adobe Photoshop.

The IPTC Core is the latest revision of the International Press Telecommunications Council IIM schema, designed to use the Extensible Metadata Platform (XMP) developed by Adobe in 2001.

XMP was first introduced in Adobe Photoshop 7.0 and Adobe Acrobat 5.0. With XMP, legacy IPTC IIM metadata, new and customised metadata, and metadata from other standards, such as EXIF camera data, can be recorded using a common XML-based data format ([http://www.w3.org/XML/](http://www.w3.org/XML/)). This information can be stored inside JPEG, TIFF and PSD files, as well as other file types including PDF. Since its introduction, a number of other software vendors have added XMP support to their products.

## IPTC metadata field reference

| Panel | Field | XMP/IIM key | Description |
| --- | --- | --- | --- |
| IPTC Contact | Creator | [Creator] | Your name, or the name of the person who created the photograph. If the photographer’s identity must be protected, a company or organisation name may be used instead. Once saved, this field should not be changed. |
| IPTC Contact | Creator’s Job Title | [CreatorJobtitle] | The photographer’s job title, such as Staff Photographer, Freelance Photographer or Independent Commercial Photographer. The Creator field should also be completed. |
| IPTC Contact | Address | [CiAdrExtadr] | Company name and postal address for contact by mail. |
| IPTC Contact | City | [CiAdrCity] | The city in which your business is located. |
| IPTC Contact | State/Province | [CiAdrRegion] | The state or province in which your business is located. Use the full name where possible for international clarity. |
| IPTC Contact | Postal Code | [CiAdrPcode] | The local postal code, such as a ZIP code or postcode. |
| IPTC Contact | Country | [CiAdrCtry] | The country in which your business is located. |
| IPTC Contact | Phone | [CiTelWork] | Your business or work telephone number. Separate multiple numbers with commas and use full international format where possible. |
| IPTC Contact | Email | [CiEmailWork] | Your business or work email address. Separate multiple addresses with commas. |
| IPTC Contact | Website | [CiUrlWork] | Your business website URL. Separate multiple addresses with commas. |
| IPTC Content | Headline | [Headline] | A brief, publishable synopsis of the photograph. Do not confuse this with the Title field. |
| IPTC Content | Description | [Description] | A caption describing who, what and why is shown in the photograph. Include names, roles and relevant location details where appropriate. |
| IPTC Content | Keywords | [Keywords] | Free-text keywords, terms or phrases that describe the subject matter of the photograph. |
| IPTC Content | IPTC Subject Code | [SubjectCode] | One or more 8-digit IPTC Subject NewsCode values from the controlled vocabulary at [http://www.newscodes.org/](http://www.newscodes.org/). |
| IPTC Content | Description Writer | [DescriptionWriter] | The person involved in writing, editing or correcting the photograph description. |
| IPTC Image | Date Created | [DateCreated] | The date the photograph was taken, not the date it was scanned or edited. |
| IPTC Image | Intellectual Genre | [IntellectualGenre] | The type of use or journalistic character of the photograph, such as daybook, obituary, press release, actuality, interview or feature. |
| IPTC Image | Scene | [Scene] | One or more 6-digit IPTC Scene NewsCode values from the controlled vocabulary. |
| IPTC Image | Location | [Location] | The specific location shown in the photograph, such as an area within a city, a landmark or a natural monument. |
| IPTC Image | City | [City] | The city pictured in the photograph. |
| IPTC Image | State/Province | [Province-State] | The state or province pictured in the image. Use the full name where possible. |
| IPTC Image | Country | [Country] | The full verbal name of the country pictured in the photograph. |
| IPTC Image | ISO Country Code | [CountryCode] | The ISO country code for the country pictured in the photograph, displayed in uppercase letters. |
| IPTC Status | Title | [Title] | A shorthand reference for the image, such as a filename or story name. Do not confuse this with Headline. |
| IPTC Status | Job Identifier | [JobID] | A number or identifier used for workflow handling, image tracking, transmission or routing. |
| IPTC Status | Instructions | [Instructions] | Instructions from the provider or creator to the receiver, such as embargoes, reproduction restrictions, capture notes or additional credit requirements. |
| IPTC Status | Provider | [Provider] | The person, agency or organisation providing the photograph. |
| IPTC Status | Source | [Source] | The original owner or copyright holder of the photograph. Treat this as a write-once field. |
| IPTC Status | Copyright Notice | [Copyright] | The copyright notice identifying the current owner of the copyright. Use the form appropriate to your country. |
| IPTC Status | Rights Usage Terms | [RightsUsageTerms] | Text instructions explaining how the photograph can legally be used. |