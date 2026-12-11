# Indexs and Sequences

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/2729312260/Indexs+and+Sequences>

* * *

An **index** is a database structure that helps the database find rows more quickly, much like the index at the back of a book helps you find a topic without reading every page. Indexes are commonly created on columns that are searched, filtered, joined, or sorted often.

A **sequence** is a database object that generates a series of unique numbers. Sequences are often used to create unique identifiers, such as primary key values, for new records.

* **Index:** improves read/query performance, but uses extra storage and can make inserts or updates slightly slower because the index must also be maintained.
* **Sequence:** provides the next number in order when requested, helping ensure new records get unique IDs.

In short, an index helps you **find existing data faster**, while a sequence helps you **generate new unique values**.

# Why are they important to ImgArchve

When an image is imported into the archive it receives a sequence number that serves as its unique ID within the archive. If the archive is regenerated, a new sequence number is assigned. This table is a read only table as sequence identtifiers are not deleted. However the images that they locate can be deleted see [Image Control](/wiki/spaces/ImgaWiki/pages/2230714404/Image+Control).

## **Sequence Identifier Table**

This table uses the sequence identifier as the index. This table is updated as new images are added to the archive. Note this is not updated when images are deleted.

* Sequence id for the row
* short image path
* file name
* file size in bytes
* CRC checksum
* MD5 string
* unique id string
* version number
* exif date
* database id referencing owner DB

## The Index Table

The Image Status table cantains the status of all images. see [Image Control](/wiki/spaces/ImgaWiki/pages/2230714404/Image+Control).

One of the functions of this table is to flag if an image is deleted. However this then means that some images in the **Sequence Identifier Table** will be deleted