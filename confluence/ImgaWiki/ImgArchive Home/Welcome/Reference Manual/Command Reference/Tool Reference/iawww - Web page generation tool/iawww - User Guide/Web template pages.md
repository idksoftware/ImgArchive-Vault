# Web template pages

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/2625404929/Web+template+pages>

* * *

The User space can display a version of the user space in a Web Browser.

In order for this to happen Html pages must be available to contain the images contained within the archive. In addition Metadata detailing these images may need to be included in these pages.

This will display the images. However a means of navigation to the images needs to be made available. This means navigation pages will also needs generating.

ImgArchive supports this html page generation using html templates.

HTML Templates

These templates are normal html pages and can be displayed in a Web Browser. The difference is there a extra tags that define where replacement text is to placed. This text maybe the paths to images, metadata or navigation information. This replacement text is used by ImgArchive when generating new pages for each of the new images added into the Picture space. Where necessary new navigation pages are generated from the navigation templates.

This gives you the user direct control over the contents of the generated html pages.

Associated resources

Normally html is supported by both styles in the from of CSS files and scripts in the from of .js files.

These will be placed in the spaces root ".imga" folder. This folder will contain "styles", scripts and html. This follows standard website design rules.

Replacement text

The replacement text comes in three types:

* Image Metadata
* File paths
* Generated information

Image Metadata

This is the image Metadata read from the accompanying Metadata XML file. This can be put into they associated html pages.

File Paths

These cover the current image and other paths associated with the current images such as paths needed for navigation.

Generated information

This is generated to support things like the number of images in a folder, the total size of images in a folder etc.

Template names

So the generation tool knows the function of the template page, pages have known names. These are as follows:

* .Metadata.html - contains metadata information for the current image.
* Image.html - Is the container for the current image, metadata and navigation.
* Address.html - the container for the current folder contents.
* Year.html - Year navigation page
* Index.html - Root html page for the space.

The Html page generation process

As the user spaces are optional. Any configuration stored in the user space can be through of as temporarily and may be deleted if the user deletes or refreshes the space. The space configuration is stored in the main configuration folder and is copied to the spaces root ".imga" folder when required before generation takes place.

For example: if all the Archives images where automatically got out of the archive into the picture space then any image in RAW format converted into a preview jpg file then the entire archive will be available to view using a Web Browser.

In order to make this a reality a number of action needs to be taken:

The Picture space needs to be enabled.

Auto-gets needs to be enabled. This copies any new image into the Picture space when imported.

H