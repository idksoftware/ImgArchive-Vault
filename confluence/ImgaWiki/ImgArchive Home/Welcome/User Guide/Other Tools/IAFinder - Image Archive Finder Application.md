# IAFinder - Image Archive Finder Application

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/2623799297/IAFinder+-+Image+Archive+Finder+Application>

* * *

## Introduction

**IAFinder** is a powerful command-line search and query tool for the ImgArchive Digital Asset Management system. Developed by IDK Software Ltd, IAFinder enables photographers and digital asset managers to efficiently locate images within their archive using sophisticated metadata-based search criteria. As part of the broader ImgArchive ecosystem, IAFinder provides the essential capability to quickly find specific images in large collections without manually browsing through endless folder hierarchies.

### Overview

ImgArchive is a Digital Asset Management (DAM) system designed specifically for photographers, focusing on organizing, versioning, and safely storing digital images. IAFinder serves as the search interface to this archive, allowing users to query images based on their extensive metadata properties including EXIF, IPTC, and custom descriptive information.

The application operates on ImgArchive's organized file structure where images are stored alongside their metadata in XML format, enabling fast and efficient searching without requiring a database server.

## Purpose and Philosophy

IAFinder addresses a common problem faced by photographers and content creators: **locating specific images in large collections**. Rather than spending hours browsing through folders or relying on folder naming conventions, IAFinder allows you to search by the actual content and metadata of your images.

The tool follows these design principles:

* **Metadata-Driven**: Search by any metadata property, not just filenames
* **Flexible Filtering**: Combine include and exclude criteria for precise results
* **Multiple Output Formats**: Results suitable for both human reading and machine processing
* **Self-Contained**: Works directly with the file system, no database server required
* **Automation-Friendly**: Silent and quiet modes for scripting and batch operations

## Key Features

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

### Output Management

* **File Output**: Save results to a file using `--file` option
* **Console Output**: Display results directly to the terminal
* **Incremental Logging**: Automatic versioning of search log files
* **Dual Logging**: System logs saved separately from user output

## Architecture and Components

### Core Components

**IafinderApp** - Main application class that orchestrates the search process

**FindTool** - Core search engine implementing the filtering logic

* Manages include/exclude property lists
* Processes image directories recursively
* Validates images against metadata criteria

**SearchTextOut** - Output formatter and writer

* Handles all four output formats
* Manages file writing and console output
* Includes search metadata in results

**MetadataSchema** - Defines all searchable properties

* Maps property names to internal schema
* Provides type information (Text, Integer, Float, Date)
* Enables property name validation

### Application Flow

1. **Initialization**
    * Parse command-line arguments
    * Load configuration from ImgArchive home
    * Validate archive location
2. **Search Setup**
    * Parse include/exclude criteria
    * Build property filter lists
    * Initialize FindTool with root path
3. **Search Execution**
    * Traverse archive directory structure
    * For each image: Load metadata XML file
    * Apply include filters (must match all)
    * Apply exclude filters (must not match any)
    * Add matching images to results list
4. **Output Generation**
    * Format results in requested output type
    * Generate system log (XML)
    * Generate user output (specified format)
    * Write to file or console

## Primary Commands

### search

Execute a search query with specified criteria