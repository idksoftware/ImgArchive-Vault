# History Data Structure

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/2226913285/History+Data+Structure>

* * *

> The History tracks changes to the **images status**. see [Images Status](/wiki/spaces/ImgaWiki/pages/2230714404/Image+Control)

Two types of history are supported.

* **System history** — global history for all images
* **Image history** — individual images

Both used the same structure as the image status, except the date appears at the start.

# System History

Each time an image changes status, the system records it in the history. You can find this in the System history folder, typically at:

> C:\ProgramData\IDK-Software\ImgArchive\history

The Sytem history is organised by year and day: a folder is created for each day the system history is updated, and files are generated containing the system history data.

A second copy is exported to the user space this is so it is accessable to the user but protected by having the primary copy in the ImgVault space.

# Image Hisory

Like the system history, the Image History records image status changes. However, this applies on an individual basis.

System history folder, typically at:

> C:\ProgramData\IDK-Software\ImgArchive\pi\history

The Image history is organised by images added year and day: a folder. A file with the images file name with the extention **.hst** is is created to cantain the image history data. For exaples:

> history\2009\2009-03-13\DSC_5568-04.JPG.hst

This will contain the image history for 2009-03-13\DSC_5568-04.JPG