# journal - Documents the progress of actions carried out on an set of images

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/1764032555/journal+-+Documents+the+progress+of+actions+carried+out+on+an+set+of+images>

* * *

### What is a Journal in ImgArchive?

In ImgArchive, a **Journal** is a structured, append‑only record of everything that has been _done_ to a specific set of images. Where manifests and indexes describe **what exists**, a journal documents **what happened and when**.

You can think of it as an audit log for image operations.

* * *

### Purpose of Journals

Journals exist to:

* **Record actions** performed on images
    * e.g. ingest, re‑ingest, export, move, rename, delete, checksum‑fix, metadata updates.
* **Tie actions to image identity**
    * Each entry references stable identifiers (e.g. hash, UUID, primary index address).
* **Preserve provenance**
    * You can reconstruct _how_ an image ended up in its current state.
* **Support reproducible workflows**
    * Journals allow you to repeat or reverse a known sequence of operations.

* * *