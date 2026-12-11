# The User Space

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/1865711617/The+User+Space>

* * *

The user space is where you work with the archive. These spaces are divided into functional areas, all optional. They are detailed below:

[The Work Space](/wiki/spaces/ImgaWiki/pages/799376477/The+Workspace) - Used for editing images. Images can be checked out from the archive for editing and checked back in as a new version of the original.

[The Picture Catalogue](/wiki/spaces/ImgaWiki/pages/800949056/The+Picture+Catalogue) - Provides a copy of archive images for browsing. It contains images stored directly in the archive, which may include viewable files and raw camera files.

[The WWW Catalogue](/wiki/spaces/ImgaWiki/pages/801080224/The+WWW+Catalogue) - A catalogue viewable directly in a web browser.

By default, all spaces sit under the main ImgArchive folder, usually in your user folder. You can move this folder if your user folder lacks space. You can also move individual spaces — for example, store the Picture Catalogue on another drive while keeping the Work Space in your user folder.

How you use the user spaces is up to you. For example, keep a small set of working images in the Work Space, store pictures on another drive, and place the WWW space on a network drive so a second PC can run a web server from the shared WWW space.

If the Work Space automatically contains the archive’s complete contents, the Picture Catalogue is largely redundant. Likewise, if there is no web catalogue, the WWW Catalogue is unnecessary.

In addition, a hidden folder named .imga contains the raw log files. The system displays these logs to users as web pages, not in raw form. The HTML versions of the logs are in the folder’s html subfolder. Normally, users access them via the main index.html file. see [Raw log file repository](/wiki/spaces/ImgaWiki/pages/2784198657/Raw+log+file+repository)

## How the images are managed

One of the main principles of ImgArchive is to keep your images save from harm. All the spaces are populated from the Vault. If any of the images in the spaces are damaged or deleted a fresh copy can be uploaded from the Vault. This also means you can delete images that are not required. If they are needed again then a fresh copy can be made from the vault.

This means you can deduce image is the workspace to a working set of images and not the complete archive. This can also only keep say this years images in the pictures space and an edited set of images in the WWW space.

## Metadata

ImgArchive keeps the master image metadata in the Vault. when an image is uploaded from the vault the metadata associated with the images is also uploaded. The Metadata takes only a small amount of disk space and as the user spaces may not be located is the same place each user space will contain copy of the metadata for each of the images contained in that space.

The Metadata is normally not viewed by the users so is hidden in a sub-folder named “.imga” this contains a copy of the metadata in CSV, XML, JSON and Html,