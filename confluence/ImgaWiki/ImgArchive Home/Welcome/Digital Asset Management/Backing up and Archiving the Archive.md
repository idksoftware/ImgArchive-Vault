# Backing up and Archiving the Archive

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/1756397620/Backing+up+and+Archiving+the+Archive>

* * *

# DAM backup and archiving

**Executive summary:** Effective Digital Asset Management (DAM) requires both backups and archives. Backups protect against short-term data loss and support recovery after failures. Archives preserve assets for long-term retention, compliance, and future use. Treat them as complementary processes with separate schedules, storage locations, and ownership.

## Why the distinction matters

Although “backup” and “archiving” are often used interchangeably, they serve different purposes in a DAM process. A backup is designed for recovery: it preserves a recent copy of data so assets can be restored after deletion, corruption, system failure, or another incident.

## Backup: short-term recovery

A backup is a point-in-time copy of current data. It is usually refreshed on a regular cycle, with older copies overwritten as assets change. To be useful, backups should run frequently enough to meet the organisation’s recovery needs and should be tested regularly to confirm assets can be restored.

ImgArchive creates backups whenever an image is imported or checked-in the vault

## Archiving: long-term retention

Archiving is a long-term, controlled strategy for retaining assets that must be preserved but are no longer in active use. Archived files may need to be kept for years or decades. Store them securely, ideally with at least one offsite copy and multiple remote copies, depending on the asset type and organisational requirements. Most media have a retention date, after which they may no longer store data reliably. A retention schedule can set out when to rewrite the data to prevent its loss.

### Retention schedules

Retention schedules are the foundation of effective DAM management. They define how long to keep assets, where to store them, who is responsible for them, and what to do when they are no longer needed. These schedules should reflect legal, regulatory, operational and historical requirements. Home users can apply the same principle by deciding how to preserve images for the future.

## Cloud Backups and archiving

**Summary:** Cloud storage provides scalable, everyday access to files, while cloud backup protects data by keeping recoverable copies for incidents such as deletion, hardware failure, cyberattack, or disaster. Used together, they help organisations improve availability, resilience, and business continuity.

## What is cloud storage?

**Cloud storage** is a way to store digital data on remote servers managed by a third-party provider. These servers are hosted off-site, and the provider is responsible for maintaining, securing, and making the data available. Users can access the data through public or private internet connections, provided they have network access and the right permissions.

This model allows organisations to store, access, and manage data without building or operating their own data centres. It also provides scalability, making it easier to increase or reduce storage capacity as needs change.

## NAS vs DAS

Directly Attached Storage (DAS) and Network Attached Storage (NAS) are two distinct storage solutions, each suited for specific use cases based on scalability, sharing, and cost considerations.

DAS refers to storage devices directly connected to a single computer. It is simple, cost-effective, and ideal for individual users or small businesses. DAS is easy to set up and provides sufficient storage at a low cost. However, it lacks scalability and file-sharing capabilities across multiple devices or operating systems.

NAS, on the other hand, connects to a Local Area Network (LAN), enabling multiple users to access and share files across various devices and operating systems. It operates at the file level, offering greater flexibility, higher capacity, and scalability. While NAS is more complex and expensive than DAS, it is well-suited for larger environments where centralized file sharing and management are critical.

## Backup vs archiving

| Area | Backup | Archiving |
| --- | --- | --- |
| Purpose | Recover data after loss, corruption, or system failure. | Preserve assets for long-term access, compliance, or historical value. |
| Timeframe | Short-term and regularly refreshed. | Long-term and stable. |
| Data state | Point-in-time copy of active data. | Retained copy of assets that may no longer be actively used. |
| Change pattern | Older versions are often overwritten according to the backup cycle. | Content should remain controlled and largely unaltered. |
| Storage approach | Frequent copies stored for quick restoration. | Secure, resilient storage, ideally including offsite and remote copies. |

## Checklist and best practices

seen not just for image archives but as for general computing policies.

* Define separate backup and archive policies.
* Set clear retention schedules for different asset types.
* Back up active DAM content frequently enough to meet recovery requirements.
* Test restoration regularly to ensure backups are usable.
* Store archives securely, with offsite or remote copies where possible.
* Review legal, regulatory, operational, and personal retention needs periodically.