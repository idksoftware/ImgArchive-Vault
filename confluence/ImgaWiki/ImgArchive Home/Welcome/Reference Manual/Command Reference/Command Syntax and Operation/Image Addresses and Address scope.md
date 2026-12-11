# Image Addresses and Address scope

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/1881440257/Image+Addresses+and+Address+scope>

* * *

# Image Addresses

All images in the archive have a unique address and name. The address corresponds to the date the image is stored under. For example, an image stored in 2021 with a month of 04 and a day of 13 would have an address of 2021-04-13. The image name will be unique for that day, such as 5167.png.

To fully address an image in the archive, the format would be <date address>/<image name>. In this case, it would be 2021-04-13/5167.png.

# Address Scope

Address scope refers to the method of addressing a single image or a range of images. To select an image or multiple images in the archive, you need to use their image address, and for selecting multiple images, an address scope. Several commands require the address scope argument to specify a range of images in the archive.

## Syntax

The address-scope syntax is:

```java
<date-scope>/<filename-scope>.<extension-scope>|<version>
```

Each part may be a literal, a wildcard, or a range where supported.

* **Date scope:** `<year>-<month>-<day>` — e.g. `2025-05-11` or `2025-05-*`.
* **Filename scope:** the filename without extension; e.g. `DSC89678` or `*`.
* **Extension scope:** the file extension without the leading period; e.g. `nef`, `jpg` or `*`.
* **Version:** a version number or a range of versions.

Example: `2025-05-11/DSC89678.nef`

`<date-scope>/<filename-scope>.<extension-scope>` — note the period between filename scope and extension scope.

Single addresses and simple scopes using wildcards.

Scopes are subdivided into:

* Date scope: `<year>-<month>-<day>`
* Filename scope: `<filename>.<extension>`

Thus the full address scope is:

`<year>-<month>-<day>/<filename>.<extension>|<version>`

For example:

2025-05-11/DSC89678.nef

### Version

The image version number. When the address scope forms part of a search, you may specify a range in this form:

<001:099>

## Syntax

The address scope syntax is:

```java
<date-scope>/<filename-scope>.<extension-scope>|<version-scope>
```

Each part can be a literal value, a wildcard, or a range where supported.

* **Date scope:** `<year>-<month>-<day>`, for example `2025-05-11` or `2025-05-*`.
* **Filename scope:** the filename without the extension, for example `DSC89678` or `*`.
* **Extension scope:** the file extension without the leading period, for example `nef`, `jpg`, or `*`.

Example: `2025-05-11/DSC89678.nef`|[0-4]

### Wildcards

Wildcards are powerful tools in search templates. In ImgArchive, the asterisk (*) represents all values in any field within the scope.

Dates are formatted as <year>-<month>-<day>. For example, 2021-04-13 selects all images taken on April 13, 2021. To broaden the selection, the wildcard can be used to include any group in the address. For instance, "*-*-*" selects all images in the archive, while "2022-01-*" selects all images from January 2022.

Filenames and extentions are formatted as <filename>.<extention> however like dates, to broaden the selection, the wildcard can be used to include any group of filenames and extentions

## Date ranges

Date ranges allow you to specify a lower and upper date to match images.

Two date addresses can be used to define the start and end of a range.

Date range: <date-scope> + <date-scope>

Example:

```java
2020-01-06 : 2020-07-06
```

Multi-date ranges

Multi-date range: { <date-range> , <date-range> , … }

### Examples

```java
{ 2020-01-06 + 2020-07-06 , 2024-01-06 + 2024-07-06 }
```

`{ 2020-01-06 + 2020-07-06 , 2024-01-06 + 2024-07-06 }/*.jpg` combines a multi-date range with a filename and extension scope. In plain language, it matches every `.jpg` image whose date address falls within either 6 January 2020 to 6 July 2020, or 6 January 2024 to 6 July 2024.

* **Date scope:** `{ 2020-01-06 + 2020-07-06 , 2024-01-06 + 2024-07-06 }` means either of the two listed date ranges.
* **Filename scope:** `*` means any filename.
* **Extension scope:** `.jpg` means only files with the jpg extension.

**Matches:**

* `2020-01-06/DSC0001.jpg`
* `2020-05-22/holiday-photo.jpg`
* `2024-07-06/IMG_9001.jpg`

**Does not match:**

* `2021-01-06/DSC0001.jpg` because the date is outside both date ranges.
* `2024-03-10/IMG_9001.png` because the extension is `.png`, not `.jpg`.

## Filename ranges

Filename-scope

## Full Syntax

Formal syntax defines the exact rules for writing an address scope. It uses EBNF notation, where `::=` means “is defined as”, `|` means “or”, square brackets show optional parts, and repeated patterns show values that can appear more than once.

### Formal syntax (EBNF Notation):

address_scope ::= address_pattern ["/" filename_pattern] ["|" version_pattern]  
| "all" | "*"

address_pattern ::= address_list | "{" address_list "}"

address_list ::= address_item ("," address_item)*

address_item ::= date_spec | date_range

date_spec ::= year "-" month "-" day | "*"

date_range ::= date_spec ":" date_spec

year ::= digit+ | "*"

month ::= digit digit | "*"

day ::= digit digit | "*"

filename_pattern ::= filename_spec | "{" filename_list "}"

filename_list ::= filename_spec ("," filename_spec)*

filename_spec ::= image_name ["." extension] \| version_pattern | image_name ["." extension]  
| "_" | "_.*"

image_name ::= <any valid filename characters> | <any valid filename characters> filename_range | "*"

filename_range ::= "<" digit+ ":" (digit+ | "@") ">"

extension ::= <alphanumeric characters> | "*"

version_pattern ::= version_number  
| version_range  
| "*"

wildcard ::= "*" | "?"

version_number ::= digit+

version_range ::= "[" digit+ ":" (digit+ | "@") "]"

digit ::= "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9"