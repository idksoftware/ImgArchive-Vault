# Image Control

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/2230714404/Image+Control>

* * *

# Image Status

Each image within the archive has a current status. This is maintained in the checkout status table. This maintants two destinct mechanisms within the archive:

* The Check-in/check-out Mechanism
* The Delete image Mechanism

Both are independent and exclusive. for example: an image can not be check out and deleted at the same time.

This has the following Properties:

* Filename and filepath - The image identified by its filename and path
* Event - The image's current state
* Version - Current image version (0 = original)
* Date added - Date first added to the archive
* Comment - Comment associated with the event..

When ever an event is generated it is recorded in the **images history** and the **system history.**

# Status events

These are events that an image may be acted upon. these are as follows:

* Error - Represents an error event
* Added - image file resource was added to the system
* Checked out - image File was checked out for editing
* Checked in - image File was checked in after editing
* Unchecked out - image checkout operation was undone
* Deleted - image file was deleted
* Undeleted - image Deletion was undone/file was restored.

## The Check-in/check-out Mechanism

In the context of your **iavault** workflows, check-in/check-out likely maps to controlling which images are "in custody" of the archive versus checked out for editing.

**Check-out** event is the act of taking a copy of a file (or set of files) from the Archive into your local working area (workspace). Depending on the system, this can be:

* **Exclusive (pessimistic locking)** — the file is locked in the repository so no one else can modify it until you check it back in. Common in older systems like CVS, Perforce, or VSS. ImgArchive uses this method; see _Why ImgArchive uses Exclusive (Pessimistic) Check-out_.
* **Non-exclusive (optimistic)** — multiple people can check out the same file simultaneously. Conflicts are resolved at merge time. This model is used by Git and SVN (by default).

**Check-in** event (also called a _commit_ in modern systems) is the act of returning your modified file to the repository, recording the changes as a new version. The repository:

1. Stores a delta (or full snapshot) of the changes
2. Assigns a new version/revision identifier
3. Updates the change history (who changed what, when, and why — via a commit message)
4. Releases any lock (in exclusive systems)

**Added** (or "First added") is the event recorded when an image file is first ingested into the archive system. It marks the initial entry point — the moment the file goes from being an external resource to a managed asset within the archive. It's the starting state in the image's lifecycle.

**Unchecked out** is the event recorded when a check-out operation is _undone_ — i.e., the file was checked out to the workspace but is returned to the archive _without_ any edits being checked back in. It's essentially a "cancel checkout" or rollback of the check-out action, restoring the archive's exclusive lock without creating a new version. This is distinct from a check-in, which implies changes were made and a new version is recorded.

* * *

#### Typical Workflow

```java
Repository → [check-out] → Local working copy
                                  ↓ (edit)
Repository ← [check-in]  ← Modified file + commit message
```

* * *

### Why ImgArchive uses Exclusive (Pessimistic) Check-out

ImgArchive uses the **exclusive locking model** because of a fundamental difference between image editing and software source code editing:

**Images can only be meaningfully edited by one person at a time.**

Your own documentation captures this precisely:

> _"The only deviation is that in practical terms only one person can edit an image at one time. So only one editable copy is checked out to the workspace. In the case of computer source code that can be edited by more than one person so there is no constraint to the number of times a source code file can be checked out."_  
> — [The Background behind ImgArchive and DAM](/wiki/spaces/ImgaWiki/pages/1764589571/The+Background+behind+ImgArchive+and+DAM)

The reasoning breaks down into three points:

1. **No meaningful merge for images.** Unlike text-based source code, two people's edits to the same image (colour correction, cropping, retouching) cannot be automatically merged. There is no diff-and-merge tool for pixel data.
2. **Competing edits produce conflicting versions.** If two users checked out the same image simultaneously and both checked in, one edit would overwrite or invalidate the other. Exclusive locking prevents this conflict from ever arising.
3. **The archive's non-destructive model depends on a single authoritative working copy.** The Vault holds the protected original; the Workspace holds exactly one checked-out copy. This clean one-in/one-out contract is what allows ImgArchive to store each check-in as a new version without ambiguity about which edit is canonical.

In short: exclusive locking is the correct model for ImgArchive because the nature of image editing makes concurrent editing both impractical and unresolvable.

## The Delete Mechanism

An image can be deleted from the archive. This is achieved using the following states:

**Deleted** means the image has been removed from normal archive use, but it is not physically erased from storage. Instead, the archive marks the image as deleted and hides it from the main index or normal search results. This preserves the file, its version history, and its audit trail so the deletion can be reviewed or reversed later.

**Undeleted** means a previous delete action has been undone. The image is restored to the active archive index and becomes available for normal use again. Undeleting does not create a new image or reset its history; it simply changes the image state from deleted back to active while retaining the existing versions and event record.

## The Purge Mechanism