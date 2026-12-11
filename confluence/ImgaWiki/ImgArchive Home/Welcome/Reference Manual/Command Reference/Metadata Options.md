# Metadata Options

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/2718040066/Metadata+Options>

* * *

### Some commands have options that reference metadata. This maybe modifying, including and excluding metadata in searches.

Sum can be modified be users others can't as the is no reason or can create ambiguity.

metadata properties organized into categories:

#### Asset & File Information

* **File Properties**: `filename`, `filepath`, `uuid`, `mediatype`, `sha`, `crc`, `filesize`
* **Dates**: `datecreate`, `datemodified`, `dateadded`, `capturedate`

These normally can't be modified as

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