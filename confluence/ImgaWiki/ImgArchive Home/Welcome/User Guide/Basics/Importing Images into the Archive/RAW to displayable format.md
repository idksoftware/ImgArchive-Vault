# RAW to displayable format

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/1756790787/RAW+to+displayable+format>

* * *

Camera RAW format as produced by most cameras cannot be directly displayed by most file and web browsers. This means the image contents is hidden, and in most cases just a empty icon is displayed. One way to mitigate this problem would be to create a displayable image from the RAW image, in much the same way that cameras can create a RAW plus JPG pair. ImgArchive cannot create this displayable image itself, however third party tools such as Imagemagic can. For ImgArchive to use such tools ImgArchive provides hooks. These hooks call hook scripts that call the correct third party tool that will create the displayable image.