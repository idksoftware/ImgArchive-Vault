# Metadata Template

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/807141377/Metadata+Template>

* * *

# Metadata Templates for Images

## Overview

Metadata templates let you apply common metadata values to a group of images when they are imported or updated. They save time and help keep image records consistent.

For example, if you photographed a set of images at Devil’s Dyke in West Sussex, each image shares the same location. You can set that location once in a metadata template and apply it to the full import set.

## When to use metadata templates

* Use a template when several images share the same metadata, such as location, shoot details, camera setup, project, or usage notes.
* Apply a master template when importing new original images into the archive.
* Apply a derivative template when checking in edited versions of existing images.

## Master vs Derivative templates

| Template | Applies to | Property list |
| --- | --- | --- |
| Master Template | Original images imported into the master repository. | Uses the master template properties listed below, including location, shoot, camera, rights, and archive details. |
| Derivative Template | Edited versions checked back into the derivative repository. | Uses the derivative template properties listed below, including version, edit, output, rights, and source-reference details. |

A **master** image is the original image added to the archive. A **derivative** image is a modified version created from that original.

## Base vs Current templates

A **base template** is the starting template file. It contains the standard structure and default set of properties for a template type, such as the required fields for master images or derivative images.

A **current template** is the in-use copy created from a base template for a specific import, check-in job, project, or image batch. It is the version you edit with the values that apply to the images you are working on.

| Template | Purpose | When to use it |
| --- | --- | --- |
| Base template | Defines the standard properties, structure, and default fields that should be available for a template type. | Use it when setting or changing the standard template design for future jobs. |
| Current template | Stores the working metadata values for a specific import or check-in batch. | Use it when preparing metadata for the images being processed now. |

Current templates are created by copying or generating them from the relevant base template. For example, a new import job should start from the master base template, while a derivative check-in should start from the derivative base template.

* Do not edit the base template unless you are changing the standard structure or default property set.
* Create a current template from the base template for each job, project, or image batch.
* Edit the current template with the metadata values that apply to that batch.
* Use clear naming so the template type, job, date, and version are easy to identify.
* Keep older current templates where they are needed for audit, repeat processing, or version control.

## Template properties

The exact values will vary by image set, but the template files should include the shared properties that are useful for the whole group of images.

### Master template properties

* **Location:** place name, address or site, town or city, county, country, and GPS coordinates if available.
* **Shoot details:** shoot name, shoot date, event or project name, subject, description, and keywords.
* **Camera setup:** camera body, lens, focal length, exposure settings, ISO, aperture, shutter speed, and file format.
* **People and ownership:** photographer, organisation, copyright holder, credit line, and contact details.
* **Rights and usage:** licence, usage restrictions, consent or release information, embargo date, and review date.
* **Archive details:** collection, accession or job reference, original filename, import batch, master repository location, and preservation notes.

### Derivative template properties

* **Source reference:** master image identifier, original filename, collection, and relationship to the master image.
* **Version details:** derivative identifier, version number, check-in date, reason for the new version, and version notes.
* **Edit details:** editor, changes made, crop or retouching notes, colour correction, resizing, and software used.
* **Output details:** derivative filename, file format, dimensions, resolution, colour profile, compression, and intended channel or use.
* **Rights and usage:** licence, usage restrictions, credit line, expiry or review date, and any derivative-specific approvals.
* **Archive details:** derivative repository location, check-in batch, project or job reference, and processing notes.

## Creating templates

Metadata templates are text files. You can create and edit them manually in a text editor, or use the metadata command to create, view, and update them without editing the files directly.

You can also generate a blank metadata template file and then add the required values manually.

## Applying templates

Apply the master template when images are first imported into the database. The master metadata can also be updated later using the metadata command.

Apply the derivative template when an edited image is checked back into the archive as a new version.

## Viewing and updating templates

Use the metadata command to view or change metadata templates. This helps avoid manual editing errors and keeps the template structure consistent.

## Notes

* Keep templates focused on shared values only. Image-specific metadata should be added separately.
* Review templates before importing a large set of images to avoid applying incorrect metadata in bulk.
* Use clear naming so users can easily distinguish master templates from derivative templates.