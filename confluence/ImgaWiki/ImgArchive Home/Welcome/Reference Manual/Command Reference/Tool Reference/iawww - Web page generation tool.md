# iawww - Web page generation tool

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/2259714049/iawww+-+Web+page+generation+tool>

* * *

## Name

iacat <sub-command> <options>…

## Synopsis

iacat <sub-command> <options>…

[ archive <options> …] | [ sync <options> …] | [ purge <options> …] | [ validate <options> …] |

[ allow <options> …] | [ about <options> …]

The list below details the sub commands **iacat** will except as a second argument.

1. [config](/wiki/spaces/ImgaWiki/pages/2691235907/config+Configures+iawww) – Configures the web page generation environment
2. [catalogue](/wiki/spaces/ImgaWiki/pages/2628583425/catalogue+-+The+Catalogue+Tool) – Catalogue tool. Create wab pages for a Catalogue
3. [gallery](/wiki/spaces/ImgaWiki/pages/2619965441/gallery+-+The+gallery+tool) – Gallery tool. Create wab pages for a Gallery
4. [album](/wiki/spaces/ImgaWiki/pages/2634514436/album+-+The+Album+Tool) [](/wiki/spaces/ImgaWiki/pages/853114881/SETENV+-+Sets+environment+variables)– Album tool. Create wab pages for a Album
5. [picture](/wiki/spaces/ImgaWiki/pages/800949056/The+Picture+Catalogue) - Picture tool. Create wab pages for a Pictures userspace
6. [show](/wiki/spaces/ImgaWiki/pages/2692186128/show+Show+iawww+details) – Show how the system is configured.
7. [about](/wiki/spaces/ImgaWiki/pages/2691137582/about+prints+this+version+information+for+iawww+application) – prints the version information
8. [help](/wiki/spaces/ImgaWiki/pages/2691235898/help+-+On+iawww)[](https://idk-solutions.atlassian.net/wiki/pages/resumedraft.action?draftId=799375404)- On Administrative Housekeeping commands

## **Description**

The World Wide Web Tool (iawww.exe) creates web content from images and metadata.

Image Archive lacks a dedicated user interface by design, making it portable across OSs and independent of GUIs, including web-style browsers. However, it offers the picture space, which holds images and their metadata.

To extend Image Archive's capabilities, it supports collections like albums, galleries, and other image sets viewable in browsers.

The WWW tool uses the picture space as a base for user-generated image collections. Since the picture space is a collection of images with metadata reflecting the archive's contents, browsers can browse it. The WWW tool includes a command to generate web pages enabling this browsing.

iawww application offers several generators that convert the picture space and metadata into browser-ready web content. Each generator targets a specific image collection type, allowing users to publish galleries, albums, catalogues, or the entire picture space in a consistent web format.

### Using HTML templates

HTML templates define the structure, layout, and reusable page fragments used by the WWW Tool when it generates browser-ready output. They provide the common frame around generated image content, such as page headers, navigation areas, metadata presentation, styling hooks, and footer content.

The canonical template documentation lives on the [<u>Web template pages</u>](/wiki/spaces/ImgaWiki/pages/2633957383/iawww+-+ImgArchive+Web+Interface+Generator) page. Use that page as the reference for template page organisation and detailed maintenance guidance.

Template pages are stored and managed separately from the generated web output. Treat them as source material for the generators: the template pages describe how generated pages should be assembled, while the picture space and metadata provide the image-specific content that fills those templates.

When an iawww.exe generator runs, it combines the selected picture-space content and metadata with the relevant HTML templates. The generator is responsible for producing the final pages, while the templates keep the presentation consistent across galleries, albums, catalogues, and full picture-space output.

Templates are the right place to customise branding and layout. Typical safe changes include adjusting common header or footer text, adding organisation-specific branding, changing navigation wording, or refining the page structure used across generated collections. Keep generator behaviour and metadata assumptions separate from visual customisation so that templates remain easy to maintain.

Keep template pages under version control wherever possible. Versioning makes it easier to review branding or layout changes, compare template revisions, roll back mistakes, and keep generated sites reproducible across environments.

#### Example template workflow

1. Review the current guidance on the [<u>Web template pages</u>](/wiki/spaces/ImgaWiki/pages/2633957383/iawww+-+ImgArchive+Web+Interface+Generator) page.
2. Identify the template page or fragment used by the generator you plan to run.
3. Make the branding, navigation, or layout change in the template source.
4. Commit the template change to version control with a clear description.
5. Run the appropriate WWW Tool generator and review the generated pages in a browser before publishing them.

### Using Image Manifest files

Image Manifest files define an explicit set of images and associated metadata for use by WWW Tool generation workflows. Instead of relying only on the current contents of the picture space at generation time, a manifest can describe the images that should be included and the metadata values that should travel with them.

The canonical documentation for this feature is the [<u>Image Manifest files</u>](/wiki/spaces/ImgaWiki/pages/2633957383/iawww+-+ImgArchive+Web+Interface+Generator) page. Use that page as the reference for manifest structure, maintenance, and detailed usage guidance.

Use Image Manifest files when you need a repeatable or portable generation input. They are useful for publishing curated sets, rebuilding the same web output consistently, transferring a defined selection between environments, or preserving the exact image list used for a published gallery, album, catalogue, or other generated collection.

Metadata contained in a manifest file can be used in the same way as image metadata during generation. This means manifest metadata can be made available to templates, captions, filtering, sorting, and other metadata-driven presentation choices supported by the relevant generator.

In practice, the generator can be instructed to use a manifest as part of the generation workflow. The manifest then acts as a controlled input: it identifies the images to include and supplies any additional or overriding metadata needed by the generated web pages.

#### Example manifest workflow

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