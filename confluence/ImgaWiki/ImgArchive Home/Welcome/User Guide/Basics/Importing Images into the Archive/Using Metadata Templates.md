# Using Metadata Templates

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/1756397629/Using+Metadata+Templates>

* * *

Metadata templates apply bulk metadata to imported images and to new versions of existing images. They reduce manual effort by setting default values once and applying them consistently across a group of files. For example, if you import a set of photographs taken at Devils Dyke in West Sussex, shared values such as location, subject, usage rights, creator details, and copyright information can be supplied by templates rather than entered image by image.

Templates are especially useful when the same metadata is repeated across a shoot, project, customer delivery, or archive import. You can keep stable information in one template and short-term project information in another, so each image receives the correct default metadata at the point it is created or updated.

# Base and current templates

The template system is divided into two template types: Base and Current. Both templates can contain the same kinds of metadata properties, but they are intended to be used for different rates of change.

The Base template should contain values that rarely change, such as the usual photographer, organisation, creator contact details, default copyright statement, or standard usage rights. Because these values are stable, they can be maintained centrally and reused across many imports.

The Current template should contain values that are specific to the current import, job, trip, event, or editing session. For example, during a Devils Dyke holiday import, the subject might be set to “Devils Dyke holiday” and the location might be set to West Sussex. When work moves to another shoot, the Current template can be changed without disturbing the long-term Base template.

### How templates are applied to the image metadata

The Base template is applied first. Any property specified in the Base template is added to the image metadata as a default value.

The Current template is applied second. Properties specified in the Current template are also added to the image metadata and are used to describe the current import or versioning operation.

If the same property appears in both templates, the Current template takes priority and overrides the value supplied by the Base template. This allows stable defaults to be defined once while still making it easy to replace selected values for a particular set of images.

In practical terms, use the Base template for long-lived defaults and the Current template for short-lived working context. Before importing or creating versions, review the Current template so that temporary values from a previous job are not accidentally applied to the next set of images.

## Base and current template locations

The Base template is stored in the ImgArchive configuration area. It is normally maintained with `iaadmin.exe`, because changing it requires administrative privileges and affects the default metadata used more broadly.

The Current template is stored in the ImgArchive user space. It is normally maintained with `iavault.exe`, allowing the user to update metadata defaults for the current import, project, or editing session.

Use [Templated Properties](/wiki/spaces/ImgaWiki/pages/1926070293/Templated+Properties) to check which metadata properties can be included in template files and how those property names should be written.

Commands and tools that operate on templates:

* `iaadmin.exe` — use this administration tool to create, update, or replace Base template settings in the ImgArchive configuration.
* `iavault.exe` — use this user-space tool to update the Current template before importing new images or creating edited versions.
* [Templated Properties](/wiki/spaces/ImgaWiki/pages/1926070293/Templated+Properties) — reference page for the properties that can be placed in Base or Current template files.

# New images

Imported images are treated as new originals and are added to the master repository. During import, the Master metadata templates are applied to the new image metadata.

The Master Base template is applied first to provide stable defaults. The Master Current template is then applied to add the values that describe the current import. If both templates define the same property, the Master Current value overrides the Master Base value.

Before importing a new batch, confirm that the Current template reflects the images being imported. This helps prevent metadata from a previous import, such as an old subject, location, or rights statement, being applied to unrelated images.

# Edited versions of an image

When an image is edited and a new version is created, most metadata will normally remain the same as the original image. Template values can still be applied to ensure that version-specific defaults are present and that any changed metadata is applied consistently.

For edited versions, use templates to apply values that describe the new version rather than re-entering common metadata manually. This is useful when a set of derivatives, edits, or alternate outputs share the same rights, processing notes, version subject, or delivery context.

### Setting up templates

Templates are plain text files containing metadata property names and their default values. Each entry should identify the property to be set and the value that should be applied when the template is processed.

Templates may also include or reference other template files, allowing you to cascade common metadata. For example, a standard rights template can be included by default, while a project-specific template can override selected values for a particular set of images.

If a standard set of usage rights is normally applied but a different rights statement is required for a specific subset of images, create an additional template containing the revised rights. Use it for that import or versioning operation, then remove or replace it when the standard configuration should be used again.

### Standard master metadata templates

The installation should include standard Master metadata templates that provide the baseline metadata used by ImgArchive. Review these defaults before relying on them in production, particularly for ownership, copyright, usage rights, creator, and organisation fields.

### Applying template

Apply templates before importing new images or creating new edited versions so that the required metadata defaults are present from the start. The normal workflow is to update the Base template when long-term defaults change, update the Current template for the active job, and then run the import or versioning operation.

### The master template

The Master template is the set of Base and Current templates used to apply changes to Master metadata. Together, they define the defaults used when original images are added to the master repository and when metadata needs to be applied consistently across a batch.

For the list of supported template fields, see [Templated Properties](/wiki/spaces/ImgaWiki/pages/1926070293/Templated+Properties).