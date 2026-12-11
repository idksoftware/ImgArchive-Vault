# Image Manifast Files

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/2633367555/Image+Manifast+Files>

* * *

Manifest files specify the location of images in a collection, such as a gallery, catalogue, or album. They also include a title, a representative title image, and processing controls for the container. This processing creates HTML files that display the collection in its chosen format.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Collection>
<Header>
<Type>Album</Type>
<Description>A trip to Scotland, walking and climbing in the
Torridon Hills in winter</Description>
<Label>Scotland 2014</Label>
<Title>Torridon Hills, Scotland</Title>
<Subject>Torridon Hills in winter, Scotland</Subject>
<Tags>#TorridonHills #Scotland</Tags>
<Keywords>Torridon Hills, Scotland</Keywords>
<Comment>Scotland in winter</Comment>
<Author>Joe Bloggs</Author>
<Copyright></Copyright>
<TitleImage>
<Path>C:\Users\iferg\ImgArchive\Pictures\2014\2014-03-12\IMG_8289.JPG</Path>
<Title>Climbing Beinn Eighe</Title>
</TitleImage>
</Header>
<Contents>
<image>C:\Users\iferg\ImgArchive\Pictures\2014\2014-03-12\IMG_8238.JPG</image>
<image>C:\Users\iferg\ImgArchive\Pictures\2014\2014-03-12\IMG_8239.JPG</image>
<image>C:\Users\iferg\ImgArchive\Pictures\2014\2014-03-12\IMG_8242.JPG</image>
<image>C:\Users\iferg\ImgArchive\Pictures\2014\2014-03-12\IMG_8269.JPG</image>
</Contents>
</Collection>
```

## Explanation of the example XML

The example XML describes an image collection and its metadata for processing or display.

* `<Collection>` is the root element. It wraps the entire manifest, including the header information and the list of image files.
* `<Header>` contains metadata used to identify, describe, and present the collection.
    * `<Type>`: the kind of collection, such as an album.
    * `<Description>`: a longer description of the collection.
    * `<Label>`: a short display label or name.
    * `<Title>`: the main title shown for the collection.
    * `<Subject>`: the topic or subject of the images.
    * `<Rating>`: a numeric rating.
    * `<RatingPercent>`: the rating expressed as a percentage.
    * `<Tags>`: hashtag-style tags that categorise the collection.
    * `<Keywords>`: comma-separated keywords for searching or indexing.
    * `<Comment>`: an additional note about the collection.
    * `<Author>`: the credited author.
    * `<Copyright>`: copyright information, if provided.
    * `<TitleImage>`: a representative image for the collection. It acts as a visual key or thumbnail, making a library of collections more appealing and easier to scan. In this example, it contains a `<Path>` to the image file and a `<Title>` describing that image.
* `<Contents>` contains individual `<image>` entries. Each `<image>` is a file path pointing to an image in the collection. In this sample, the paths use Windows-style backslashes, such as `C:\Users\...`. Check whether backslashes need escaping if the paths are used in another format.

**Note:** The sample XML likely has a typo at the end. The closing tag should be `</Collection>`, not `<Collection>`. XML elements must close in reverse order of opening.