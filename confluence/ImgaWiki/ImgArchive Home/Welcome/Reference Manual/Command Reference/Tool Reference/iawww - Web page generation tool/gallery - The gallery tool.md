# gallery - The gallery tool

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/2619965441/gallery+-+The+gallery+tool>

* * *

## What is a Photo Gallery?

A photo gallery is a curated collection of images presented together so users can browse them as a set. In ImgArchive, a gallery combines a cover/index page, a thumbnail page, and image detail views, with each image linked to its metadata.

The gallery tool is used to manage galleries. A gallery has a main index page that acts as a cover for the main gallery page. The gallery page displays thumbnails, one for each image that makes up the gallery. When a user clicks a thumbnail, the full image detail view is revealed.

The gallery tool supports multiple galleries from one root folder.

The configuration for the galleries is a simple XML listing each of the images in the gallery. This XML file also contains the details of the cover image.

### Generating a gallery (manifest + HTML templates)

To generate a gallery, start with a gallery root folder that contains the gallery manifest XML file and the HTML template files used to build the gallery pages. The templates are stored under the `.imga/resources` folder in the gallery root.

```java
<gallery-root>/
  gallery-manifest.xml
  .imga/resources/
    gallery-index.html
    gallery-thumbnails.html
    image-detail.html
```

**Prerequisites**

* A root folder for the gallery. This folder is the working location for the manifest, templates, and generated output.
* A gallery manifest XML file in the gallery root. The manifest lists the images in the gallery and identifies the cover image.
* HTML template files under `.imga/resources` for the gallery index or cover page, the thumbnails page, and the image detail page.
* Access to the images, either by exporting them from the archive or by referencing images already available in the pictures space.

**Generation process**

1. Create or select the root folder for the gallery.
2. Add or author the gallery manifest XML file. Include the images that make up the gallery and the details of the cover image.
3. Add the HTML template files under `.imga/resources`. Typically these templates cover the gallery index, thumbnail listing, and image detail pages.
4. Run the gallery generation tool for the root folder. Use the normal gallery generation command or workflow for the environment; the exact command depends on how the tool is installed.
5. During generation, the tool reads the manifest, resolves each image from the archive or pictures space, loads the image metadata and path information, and renders the templates using token substitution.
6. The tool writes the generated pages: an index or cover page, a thumbnail listing page, and one detail page for each image, with links between the pages.

**Template token substitution**

The HTML templates act as page skeletons. When generation runs, token values are made available from the manifest, image metadata, image address, and file path or URL information. These values are substituted into the template files so that generated pages can show image titles, descriptions, metadata fields, thumbnail or full-image paths, navigation links, and gallery-level information.

**Notes and edge cases**

* Multiple galleries can be generated from one root folder when the configuration defines more than one gallery.
* Images can be exported from the archive with metadata, or the generated gallery can reference images in the pictures space. Referencing existing images can reduce storage usage and makes shared images available to more than one gallery.
* When images are exported, the image address is prepended to the file name to help prevent name clashes.

Images contained within the gallery can be exported from the archive with their metadata. The image file names are prepended with the image address to prevent name clashes. Alternatively, galleries can reference images in the pictures space. This provides flexibility and can reduce storage requirements if a large number of galleries are created. Additionally, if an image is included in more than one gallery, the image will be shared.

**Web page generation**

This is similar to the way web pages are generated in the pictures space. Both the image pages and gallery pages can be templates. These are placed in the root of the gallery under the ".imga" folder, in a sub-folder called "resources". When pages are generated, both metadata and path information are loaded into the page generator so text substitution within the template pages can take place.