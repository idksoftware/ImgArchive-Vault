# The Edit Work flow

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/807338025/The+Edit+Work+flow>

* * *

The Edit Workflow is the process for modifying an image that is already stored in the archive, while preserving the integrity of the original. It is built around a **check-out / check-in** model, similar to version control systems like SVN or Git, but adapted for images.

### Why it works this way

Unlike source code, two people cannot meaningfully merge edits to the same image. ImgArchive therefore uses **exclusive (pessimistic) locking** — only one editable copy can exist at a time.

### The steps

1. **Check out** — The image is copied from the protected Vault into the Workspace. The Vault copy remains untouched and locked against competing edits. ImgArchive records who checked it out and when.
2. **Edit** — You open and modify the Workspace copy using your normal image editing tools (colour correction, cropping, retouching, resizing, format conversion, etc.). The original in the Vault is never touched.
3. **Check in** — When editing is complete, the Workspace copy is returned to the Vault. ImgArchive stores it as a **new version** rather than overwriting the original. The new version is marked current; all previous versions remain available for history, comparison, or recovery.
4. **Abandon (optional)** — If you decide not to keep the edits, you can **uncheck out** — discard the Workspace copy without creating a new version. The Vault is left exactly as it was.

### Key concepts

| Concept | Meaning |
| --- | --- |
| **Vault** | Protected store; originals and all versions live here |
| **Workspace** | Controlled editing area; holds the single checked-out copy |
| **Check-out** | Copies image from Vault → Workspace; locks it for editing |
| **Check-in** | Returns edited copy to Vault as a new version |
| **Uncheck-out** | Cancels the edit; no new version is created |
| **Versioning** | Every check-in creates a new version; nothing is overwritten |

This non-destructive model means you can always revert to any earlier version, and the archive's integrity is never at risk during editing. [Images Status](/wiki/spaces/ImgaWiki/pages/2230714404/Image+Control) | [What is ImgArchive](/wiki/spaces/ImgaWiki/pages/799375952/What+is+ImgArchive)