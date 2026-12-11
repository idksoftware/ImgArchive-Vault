# Default template files

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/879427585/Default+template+files>

* * *

# Image archive template documentation

This page describes how the image archive template files are layered and how to create a derivative template. Use `master.tpl` as the entry point: it includes the shared base template and then applies the current overrides.

## Template overview

* `master.tpl` includes the vendor base template, `master_base.tpl`, and `master_current.tpl`.
* `master_base.tpl` defines the standard metadata fields grouped by Description, Camera, Location, and IPTC.
* `master_current.tpl` overrides the fields that should be customised for the current working set.
* Use a derivative template when you need image- or project-specific values while preserving the structure from the master templates.

## master.tpl

```java
include C:\ProgramData\IDK-Software\ImgArchive\templates\base.tpl
include master_base.tpl
include master_current.tpl
```

## master_base.tpl

The base template contains the full set of standard metadata defaults, organised into logical field groups.

### Description

```java
Label = "Label of the image"
Title = "Title of image"
Subject = "Subject of image"
Description = "Add a description here"
Rating = "2"
RatingPercent = "80"
Keywords = "Image,Keywords,go,in,here"
Tags = "Tags,go,in,here"
Comment = "A comment"
Author = "Your name"
Copyright = "Iain Ferguson"
```

### Camera

```java
Maker = "Camera make"
Model = "Camera Model"
```

### Location

```java
Latitude = "Latitude"
Longitude = "Longitude"
Location = "Location"
Scene = "The scene in the image"
```

### IPTC

```java
SourceUrl = "Some Text"
UsageRights = "Private"
CopyrightUrl = "IainFerguson@idk.co.uk"
Headline = "Headline here"
Category = "The category of the image"
Source = "Source of image"
Instructions = "Some Instructions"
Creator = "The creator"
JobTitle = "Your Job title"
Address = "Your address"
City = "Your City"
State = "Your state"
PostalCode = "Your Post code"
Country = "Your Country"
Phone = "Your Phone"
Email = "i.ferguson@idk.co.uk"
Website = "www.YourWebsite.com"
```

## master_current.tpl

The current template lists the fields that are expected to be updated for the current project or batch. Values here override the defaults from `master_base.tpl`.

```java
Description = "Add a description here"
Copyright = "Iain Ferguson"
CopyrightUrl = "IainFerguson@idk.co.uk"
Label = "Label of the image"
SourceUrl = "Some Text"
UsageRights = "Private"
Keywords = "Image,Keywords,go,in,here"
Tags = "Tags,go,in,here"
Headline = "Headline here"
Category = "The category of the image"
Source = "Source of image"
Instructions = "Some Instructions"
Scene = "The scene in the image"
Creator = "The creator"
JobTitle = "Your Job title"
Address = "Your address"
City = "Your City"
State = "Your state"
PostalCode = "Your Post code"
Country = "Your Country"
Phone = "Your Phone"
Email = "Your@Email.com"
Website = "www.YourWebsite.com"
Title = "Title of image"
Subject = "Subject of image"
Comment = "A comment"
Author = "Your name"
```

## Derivative template

Create a derivative template for image-specific or project-specific metadata. Keep the same field names and only change the values that need to differ from the master templates.

### Description

```java
Label = "My Label of the image"
Title = "My Title of image"
Subject = "My Subject of image"
Description = "My description here"
Rating = "4"
RatingPercent = "60"
Keywords = "My,Image,Keywords,go,in,here"
Tags = "My,Tags,go,in,here"
Comment = "My comment"
```