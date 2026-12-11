# General Configuration

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/1918599225/General+Configuration>

* * *

## Introduction to ImgArchive configuration

ImgArchive configuration defines how the service stores image assets, imports and indexes source content, reads EXIF and metadata, applies tagging and mapping rules, enforces retention and archiving policies, manages authentication and permissions, and reports operational health.

Configuration is typically managed through the ImgArchive configuration file and environment variables. Use the configuration file for version-controlled defaults, and environment variables for deployment-specific values such as paths, credentials, feature flags, and service endpoints.

Key configuration areas covered later in this page include:

* Storage locations and archive paths
* Indexing and import sources
* EXIF and metadata reader settings
* Tagging, classification, and mapping rules
* Retention, clean-up, and archiving policies
* Authentication, roles, and permissions
* Logging, monitoring, and alerting

For detailed setup, see the sections below for [Storage locations](#storage-locations), [Indexing and import sources](#indexing-import-sources), [Metadata readers](#metadata-readers), [Tagging and mapping rules](#tagging-mapping-rules), [Retention and archiving](#retention-archiving), [Auth and permissions](#auth-permissions), and [Logging and monitoring](#logging-monitoring).