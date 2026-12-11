# Basics

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/2250047586/Basics>

* * *

This chapter gives details on how to get started with ImgArchive.

Many of the functions supported by ImgArchive are tasks or Workflows.

The first task is to configure the archive. Most of the configuration is defaulted other parts are optional. How the archive is configured changes the quality of the archive. For example: the backup options directly effect the resilience of the archive. Having a number of backups and offsite cloud backup makes the archive more resilient than if only one backup is selected. However more backups need more hardware and cloud backup needs probably a cloud storage subscription to be set-up. This will altermately depend on how important the images are to you.

The Vault

The Vault is the main component that is used to store images.

The Vault consistes of two Repositories. The Master containing originals and the Derivative containing versions of the originals. Both can have independent backups but need to be enabled and a path to the storage they will use.

Cloud backup can also be used to backup the Master and Derivative repositories. A free third party application is used for this purpose and supports many cloud storage providers.

One of the main Workflows is the Import Work flow.

It is important to get the configuration right in order to save a lot of work editing images metadata that may of been done in the import process without any editing required.

If you shoot RAW, one of the first tasks is to install and set-up an external EXIF reader. ImgArchive supports reading the EXIF in jpgs but only a limited ability to read RAW. This is because each camera manufacturer has its own RAW format and a lot of work needs to be put in inorder to make a RAW read plus the testing. Luckily there is free RAW reader that are fully tested and have been around for a great many years. ImgArchive interfaces with these thus giving ImgArchive the ability to read RAW EXIF.

Templates are another way to save editing metadata. Most of the properties can be defaulted. For example: if you are the main photographer then thing's like email, address personal details etc can all be put in the template.

You may also wish to rename images to be unique or with a default part of the image file name. The file name rename function can be configured from the start of importing images.

The user space

The Vault is where your images are stored but not where they are accessed for reading or modified. This is the job of user spaces. There are three user spaces:

* The Workspace - used to edit the images
* The Picture space - used for viewing the images. Both pictures and RAW image.
* The WWW space - used for viewing the image using a Web browser.

These spaces are optional. However these need to be enabled before use. These also need to have storage possibly the same size as the main Archive. Alternatively spaces can be used adhoc. Deleting images when not needed can be done.

The path to spaces can be configured independently. Additionally spaces can be enabled to automatically be updated when new images are imported.

This is the main configuration covered however there is some housekeeping task to be done but they can be proponed till later.