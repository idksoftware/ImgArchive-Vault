# iafinder - Image finder Tool

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/2349563906/iafinder+-+Image+finder+Tool>

* * *

iafinder is the find tool used to find images with the matching metadata date, and file properties criteria.

## Name

iafinder <sub-command> <options>…

## Synopsis

iafinder <sub-command> <options>…

The list below details the sub commands iafinder will except as a second argument.

1. [<u>config</u>](/wiki/spaces/ImgaWiki/pages/2691235907/config+Configures+iawww) – Configures the web page generation environment
2. [<u>catalogue</u>](/wiki/spaces/ImgaWiki/pages/2628583425/catalogue+-+The+Catalogue+Tool) – Catalogue tool. Create wab pages for a Catalogue
3. [<u>gallery</u>](/wiki/spaces/ImgaWiki/pages/2619965441/gallery+-+The+gallery+tool) – Gallery tool. Create wab pages for a Gallery
4. [<u>album</u>](/wiki/spaces/ImgaWiki/pages/2634514436/album+-+The+Album+Tool) [](/wiki/spaces/ImgaWiki/pages/853114881/SETENV+-+Sets+environment+variables)– Album tool. Create wab pages for a Album
5. [<u>picture</u>](/wiki/spaces/ImgaWiki/pages/800949056/The+Picture+Catalogue) - Picture tool. Create wab pages for a Pictures userspace
6. [<u>show</u>](/wiki/spaces/ImgaWiki/pages/2692186128/show+Show+iawww+details) – Show how the system is configured.
7. [<u>about</u>](/wiki/spaces/ImgaWiki/pages/2691137582/about+prints+this+version+information+for+iawww+application) – prints the version information
8. [<u>help</u>](/wiki/spaces/ImgaWiki/pages/2691235898/help+-+On+iawww) [](https://idk-solutions.atlassian.net/wiki/pages/resumedraft.action?draftId=799375404)- On Administrative Housekeeping commands

## **DESCRIPTION**

**IAFinder** is a powerful command-line search and query tool for the ImgArchive Digital Asset Management system. Developed by IDK Software Ltd, IAFinder enables photographers and digital asset managers to efficiently locate images within their archive using sophisticated metadata-based search criteria. As part of the broader ImgArchive ecosystem, IAFinder provides the essential capability to quickly find specific images in large collections without manually browsing through endless folder hierarchies.

### Overview

ImgArchive is a Digital Asset Management (DAM) system designed specifically for photographers, focusing on organizing, versioning, and safely storing digital images. IAFinder serves as the search interface to this archive, allowing users to query images based on their extensive metadata properties including EXIF, IPTC, and custom descriptive information.

The application operates on ImgArchive's organized file structure where images are stored alongside their metadata in XML format, enabling fast and efficient searching without requiring a database server.

## Purpose

IAFinder addresses a common problem faced by photographers and content creators: **locating specific images in large collections**. Rather than spending hours browsing through folders or relying on folder naming conventions, IAFinder allows you to search by the actual content and metadata of your images.

The tool follows these design principles:

* **Metadata-Driven**: Search by any metadata property, date range and filename template. Additionally image versions can be included in the search as part of the file name criteria.
* **Flexible Filtering**: Combine include and exclude criteria for precise results
* **Multiple Output Formats**: Results suitable for both humanate reading and machine processing
* **Self-Contained**: Works directly with the file system, no database server required
* **Automation-Friendly**: Silent and quiet modes for scripting and batch operation
* Key Features

### Comprehensive Metadata Search

IAFinder can search images based on over 80 metadata properties organized into categories:

#### Asset & File Information

* **File Properties**: `filename`, `filepath`, `uuid`, `mediatype`, `sha`, `crc`, `filesize`
* **Dates**: `datecreate`, `datemodified`, `dateadded`, `capturedate`

#### Descriptive Metadata

* **Description Fields**: `description`, `label`, `title`, `subject`
* **Classification**: `rating`, `ratingpercent`, `tags`, `keywords`
* **Rights**: `author`, `copyright`, `usagerights`, `copyrighturl`

#### Camera & Technical Data

* **Camera Settings**: `exposuretime`, `aperture`, `isospeedrating`, `exposurebias`
* **Camera Info**: `maker`, `model`, `lensid`, `lensspec`
* **Technical Details**: `focallength`, `flash`, `meteringmode`, `whitebalance`
* **Image Properties**: `width`, `height`, `bitspersample`, `resolution`, `colorspace`

#### Location Data

* **GPS Coordinates**: `latitude`, `longitude`, `gpstimestamp`
* **Geographic Info**: `location`, `scene`

#### IPTC Metadata

* **Publishing**: `headline`, `category`, `source`, `instructions`
* **Creator Info**: `creator`, `jobtitle`, `address`, `city`, `state`, `country`
* **Contact**: `phone`, `email`, `website`

### Advanced Filtering Capabilities

**Include Criteria** (`--include` / `-i`)

* Specify properties that images **must** match
* Multiple include criteria create an AND condition (all must match)
* Case-insensitive matching for easier searching

**Exclude Criteria** (`--exclude` / `-e`)

* Specify properties that images **must not** match
* Useful for filtering out unwanted results
* Can be combined with include criteria for precise searches

**Property Matching**

* Uses the MetadataSchema for property name lookup
* Automatic case conversion for property names
* Compares against stored metadata values in XML files

### Multiple Output Formats

IAFinder supports four output formats to suit different use cases:

1. **Plain Text** (`format-type=plain`)
    * Simple, human-readable list of images
    * Ideal for quick terminal viewing
    * Default format if not specified
2. **XML** (`format-type=xml`)
    * Structured output with complete search context
    * Includes search criteria (included/excluded properties)
    * Suitable for parsing by other tools
    * System log automatically saved in XML format
3. **JSON** (`format-type=json`)
    * Modern structured format
    * Easy integration with web applications and APIs
    * Compact and machine-readable
4. **HTML** (`format-type=html`)
    * Web-ready output format
    * Can be viewed directly in browsers
    * Suitable for sharing results visually

## Commands

### search

Execute a search query with specified criteria

Any metadata properties can be used in the find criteria and a range of image date criteria can be included in the search.

iafinder run --address-scope<date> --prop-included< properties list > --prop-excluded< properties list >

Result

A formated list of matching images with the properties that matched the find criteria.