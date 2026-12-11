# History

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/1758298157/History>

* * *

History helps you understand what happened to an image, when it happened, and who or what process was involved. It is important because it provides an audit trail, supports version control, helps investigate issues, and makes it easier to confirm that the correct images were edited, restored, exported, or archived.

ImgArchive records history at two levels: **Image History**, which tracks activity for an individual image, and **System History**, which provides a consolidated log of activity across the archive.

# Image History

Image History logs all activity that an image is subject to throughout its lifetime. A typical image is initially added to the archive, checked out for editing, and then checked in again. If further changes are required, the image may be checked out and checked in multiple times. This check-out/check-in cycle creates a series of versions, all of which are recorded in the Image History.

**Example:** A designer checks out `product-banner.jpg` to update the artwork. After making changes, they check it back in with a comment explaining the update. Image History shows the original version, the check-out event, the check-in event, and any new version created from the change.

# System History

System History records activity for all images in a single history log. It is typically used to review which images were checked in or checked out during a specific time frame.

**Example:** An administrator wants to review all image activity from the last week. System History can show every image that was added, checked out, checked in, unchecked out, or exported during that period, making it easier to audit recent work across the archive.

# History Information

Both history types contain the same information. Each event is stored as a separate record with the following fields:

* **Date** – the date and time when the event occurred.
* **Image file name** – the image associated with the event.
* **Event** – the activity that occurred.
* **Comment** – a message or note about the event, such as the reason for a check-in or export.

## Events

The history log captures the main activities that images undergo, including being added to the archive and being checked out or checked in. The possible events are listed below:

* **Added** – the image was added to the archive for the first time.
* **Checked out** – the image was checked out for editing.
* **Checked in** – the image was checked in after editing. If the image has changed, a new version may be created.
* **Unchecked out** – the image was returned to the archive without edits. This action fails if the image has been edited. Forcing the unchecked-out command checks the image back in without the changes.
* **Exported** – copies of the image were exported from the archive.