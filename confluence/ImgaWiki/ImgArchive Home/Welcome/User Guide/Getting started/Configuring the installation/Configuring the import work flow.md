# Configuring the import work flow

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/1767768121/Configuring+the+import+work+flow>

* * *

# Improving image imports in ImgArchive

When you import images into ImgArchive, you can use several features to make the process safer, faster and more consistent. These options help prevent duplicate file names, extract useful image information, and apply shared metadata in bulk.

## Features at a glance

* **File naming:** keeps every imported image file name unique in the archive.
* **Exif reading:** reads camera and image information from supported files, with an option to use an external reader for RAW formats.
* **Default metadata template:** applies common metadata to a batch of images so you do not have to enter it for each image individually.

## File naming

File naming ensures that each image file has a unique name within ImgArchive. Imported images can sometimes share the same file name; if a duplicate name is used, a new import could overwrite an existing image. ImgArchive helps prevent this by renaming files as needed. For more detail on why this matters, see [File naming](/wiki/spaces/ImgaWiki/pages/1731624999/File+naming).

## Exif reading

ImgArchive includes an internal Exif reader. This works well for common image formats such as JPG, which is enough if you only shoot in JPG. If you also shoot RAW images, consider installing an external Exif reader so ImgArchive can extract metadata from those files too. For setup guidance, see [Using an external Exif reader](/wiki/spaces/ImgaWiki/pages/1729396797/Using+the+external+EXIF+reader).

## Default metadata template

Use a default metadata template when you are importing a set of images that share the same details. Instead of adding the same information to each image one by one, apply the template during import to populate common fields in bulk, such as the photographer’s name and address. To create or manage these defaults, see [metadata template](/wiki/spaces/ImgaWiki/pages/807141377/Metadata+Template).