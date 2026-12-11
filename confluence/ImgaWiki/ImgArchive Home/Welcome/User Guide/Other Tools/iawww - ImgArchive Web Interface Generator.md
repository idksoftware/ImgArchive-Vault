# iawww - ImgArchive Web Interface Generator

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/2633957383/iawww+-+ImgArchive+Web+Interface+Generator>

* * *

## Overview

**iawww** (Image Archive Web) is a command-line application that generates web-based interfaces for browsing and viewing digital image archives managed by ImgArchive. It serves as the web presentation layer of the ImgArchive system, transforming organized image collections into accessible HTML galleries, catalogues, albums, and picture pages.

## Purpose

The iawww application bridges the gap between ImgArchive's file-system-based image storage and modern web-based viewing experiences. It enables users to:

* Generate static HTML galleries from archived image collections
* Create browsable web catalogues of entire image archives
* Build album pages with metadata and descriptions
* Generate individual picture pages with detailed image information
* Provide a web-accessible interface for sharing and viewing archived images

## Architecture

iawww is built on the **WWWLibrary** class hierarchy, which extends the **IABaseLib** base class. This architecture provides:

* **Configuration Management**: Reads from ImgArchive's central configuration system
* **Logging and Summary Reporting**: Comprehensive logging of generation operations
* **Network Support**: Optional event-based notifications via UDP/TCP
* **Path Management**: Integration with ImgArchive's structured file system (catalogue, gallery, picture, and album paths)

## Core Components

### 1. WWWLibrary

The main library class that provides static methods for:

* `RunCatalogueGenerator()` - Generates catalogue HTML pages
* `RunGalleryGenerator()` - Creates gallery views
* `RunAlbumGenerator()` - Builds album pages with metadata
* `RunPictureGenerator()` - Produces individual picture pages

### 2. AlbumLibrary

Manages album collections and processes album metadata including:

* Album titles, descriptions, and labels
* Author and copyright information
* Tags, keywords, and subjects
* Title images and comments
* Manifest file reading and processing

### 3. HTMLPageGenerator

Generates the actual HTML output pages for web presentation.

## Command Structure

iawww follows a sub-command architecture with the following operations:

### Primary Commands

* `cat` - Runs catalogue generation with current configuration
* `gallery` - Generates gallery pages
* `album` - Creates album pages from archived collections
* `pic` - Generates individual picture pages

### Management Commands

* `config` - Configure the catalogue tool settings
* `show` - Display current configuration information
* `sync` - Synchronize the catalogue
* `verify` - Verify catalogue consistency
* `about` - Display version and application information

### Output Options

All commands support flexible output formats:

* `--out=[plain|xml|json|html]` - Specify output format
* `--file=<filename>` - Direct output to a specific file

## Integration with ImgArchive

iawww is tightly integrated with the ImgArchive ecosystem:

1. **Configuration**: Reads from `$IMGHOME/config/config.dat`
2. **Path Structure**: Uses ImgArchive's organized directory structure
3. **Metadata**: Leverages ImgArchive's metadata management
4. **Logging**: Integrates with ImgArchive's logging system

## Typical Workflow

1. **Initialize**: iawww reads configuration from the ImgArchive home directory
2. **Setup**: Validates paths (catalogue, gallery, picture, album)
3. **Process**: Generates HTML pages based on the selected command
4. **Output**: Creates static web content in configured output directories
5. **Summary**: Produces execution summary and logs

## Use Cases

### Digital Asset Presentation

Convert your organized ImgArchive collections into professional web galleries for:

* Portfolio websites
* Client presentations
* Image collection sharing
* Online catalogues

### Archive Documentation

Generate comprehensive catalogues that document:

* Image metadata and EXIF information
* Organization and categorization
* Version history and derivatives
* Copyright and authorship details

### Album Creation

Build richly-detailed album pages featuring:

* Custom titles and descriptions
* Tagged and categorized images
* Author attribution
* Title images and cover pages

## Technical Requirements

* Requires a configured ImgArchive installation
* Depends on ImgArchive configuration in `$IMGHOME/config/`
* Compatible with Windows (uses Winsock for networking features)
* Integrates with the CLogger logging system
* Supports filesystem-based image storage

## Benefits

* **Static Generation**: Produces purely static HTML content requiring no server-side processing
* **Self-Contained**: All content is file-system based
* **Flexible Output**: Multiple format options for different presentation needs
* **Metadata Rich**: Leverages all ImgArchive metadata for comprehensive presentation
* **Photographer-Focused**: Designed with photographers' workflows in mind

## Relationship to ImgArchive

iawww is one of several tools in the ImgArchive suite:

* **iaadmin**: Archive administration and initialization
* **iacat**: Catalogue management
* **iawww**: Web interface generation (this tool)

Together, these tools provide a complete Digital Asset Management (DAM) solution designed specifically for photographers and digital image professionals.

* * *

_Part of the ImgArchive suite - A Digital Asset Management system designed by photographers for photographers._

The World Wide Web Tool (iawww.exe) creates web content from images and metadata.

Image Archive lacks a dedicated user interface by design, making it portable across OSs and independent of GUIs, including web-style browsers. However, it offers the picture space, which holds images and their metadata.

To extend Image Archive's capabilities, it supports collections like albums, galleries, and other image sets viewable in browsers.

The WWW tool uses the picture space as a base for user-generated image collections. Since the picture space is a collection of images with metadata reflecting the archive's contents, browsers can browse it. The WWW tool includes a command to generate web pages enabling this browsing.

The WWW Tool offers several generators that convert the picture space and metadata into browser-ready web content. Each generator targets a specific image collection type, allowing users to publish galleries, albums, catalogues, or the entire picture space in a consistent web format.

## Using HTML templates

HTML templates define the structure, layout, and reusable page fragments used by the WWW Tool when it generates browser-ready output. They provide the common frame around generated image content, such as page headers, navigation areas, metadata presentation, styling hooks, and footer content.

The canonical template documentation lives on the [Web template pages](#) page. Use that page as the reference for template page organisation and detailed maintenance guidance.

Template pages are stored and managed separately from the generated web output. Treat them as source material for the generators: the template pages describe how generated pages should be assembled, while the picture space and metadata provide the image-specific content that fills those templates.

When an iawww.exe generator runs, it combines the selected picture-space content and metadata with the relevant HTML templates. The generator is responsible for producing the final pages, while the templates keep the presentation consistent across galleries, albums, catalogues, and full picture-space output.

Templates are the right place to customise branding and layout. Typical safe changes include adjusting common header or footer text, adding organisation-specific branding, changing navigation wording, or refining the page structure used across generated collections. Keep generator behaviour and metadata assumptions separate from visual customisation so that templates remain easy to maintain.

Keep template pages under version control wherever possible. Versioning makes it easier to review branding or layout changes, compare template revisions, roll back mistakes, and keep generated sites reproducible across environments.

### Example template workflow

1. Review the current guidance on the [Web template pages](#) page.
2. Identify the template page or fragment used by the generator you plan to run.
3. Make the branding, navigation, or layout change in the template source.
4. Commit the template change to version control with a clear description.
5. Run the appropriate WWW Tool generator and review the generated pages in a browser before publishing them.

## Using Image Manifest files

Image Manifest files define an explicit set of images and associated metadata for use by WWW Tool generation workflows. Instead of relying only on the current contents of the picture space at generation time, a manifest can describe the images that should be included and the metadata values that should travel with them.

The canonical documentation for this feature is the [Image Manifest files](#) page. Use that page as the reference for manifest structure, maintenance, and detailed usage guidance.

Use Image Manifest files when you need a repeatable or portable generation input. They are useful for publishing curated sets, rebuilding the same web output consistently, transferring a defined selection between environments, or preserving the exact image list used for a published gallery, album, catalogue, or other generated collection.

Metadata contained in a manifest file can be used in the same way as image metadata during generation. This means manifest metadata can be made available to templates, captions, filtering, sorting, and other metadata-driven presentation choices supported by the relevant generator.

In practice, the generator can be instructed to use a manifest as part of the generation workflow. The manifest then acts as a controlled input: it identifies the images to include and supplies any additional or overriding metadata needed by the generated web pages.

### Example manifest workflow

1. Generate or obtain an Image Manifest file for the image set you want to publish.
2. Review or update the manifest metadata so it contains the captions, grouping values, sorting fields, or template values needed by the output.
3. Run the appropriate WWW Tool generator, instructing it to use the manifest as the source for the collection.
4. Review the generated pages in a browser to confirm the selected images and metadata-driven presentation are correct.
5. Regenerate from the same manifest when you need to reproduce the output consistently.

## Generator types: differences and when to use each

The WWW Tool offers several generators that convert the picture space and metadata into browser-ready web content. Each generator targets a different publishing need: curated selections, grouped albums, metadata-led catalogues, or the complete picture space.

### Gallery Generator

* **What it produces:** Web galleries for curated image sets, presented as focused browser-ready collections.
* **Best for:** Themed selections, exhibition-style collections, highlights, or visually led sets.
* **Use when:** You want to present a selected group of images as a coherent collection without exposing the whole picture space.
* **Not ideal when:** The images need to be organised as an event or project album, or when metadata searching and structured browsing are the main requirement.
* **Typical examples:** A featured selection, a themed gallery, a portfolio set, or images chosen for a publication or display.

### Album Generator

* **What it produces:** Album pages for grouped images, usually arranged around an event, project, subject, or organised collection.
* **Best for:** Collections where the grouping is meaningful and users expect to browse the images together.
* **Use when:** You already know which images belong together and want to publish them as a self-contained album.
* **Not ideal when:** The collection is primarily metadata-driven, very large, or intended to represent the whole picture space.
* **Typical examples:** Event photographs, project documentation, a trip album, or a set of images for a specific team or activity.

### Catalogue Generator

* **What it produces:** Catalogue-style pages built from image metadata for browsing, searching, and documenting structured collections.
* **Best for:** Larger collections where metadata, classification, and discoverability matter more than a simple visual presentation.
* **Use when:** Users need to find images by metadata, compare records, or browse a structured image collection.
* **Not ideal when:** You only need a small curated gallery or an informal album where detailed metadata is unnecessary.
* **Typical examples:** Asset catalogues, archive records, research image sets, documentation libraries, or collections organised by metadata fields.

### Picture Space Generator

* **What it produces:** Web pages for the full picture space, making images and their metadata accessible through a browser.
* **Best for:** Publishing the archive-wide picture space as a browsable web resource.
* **Use when:** You want browser access to the complete picture space rather than a selected gallery, album, or catalogue subset.
* **Not ideal when:** You need a limited, curated, or audience-specific collection and do not want to expose the wider picture space.
* **Typical examples:** A browser view of the full archive picture space, an internal image-browsing site, or a complete metadata-backed image repository.

### Quick decision guide

* Choose **Gallery** if you need a curated, visually focused selection.
* Choose **Album** if the images belong together as an event, project, or organised group.
* Choose **Catalogue** if metadata, searching, and structured browsing are the priority.
* Choose **Picture Space** if you want to publish the complete picture space for browser access.