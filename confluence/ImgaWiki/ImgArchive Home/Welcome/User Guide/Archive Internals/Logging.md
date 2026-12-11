# Logging

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/1757118493/Logging>

* * *

To manage ImgArchive effectively, gather feedback on the application's activity, performance and any problems. ImgArchive offers comprehensive, flexible logging. This section explains how to configure logging and interpret the logs.

## What Is a Logging

An application log is a file recording events within a software application. In this case, ImgArchive tools log these events and write them to the file. Entries can include errors, warnings and informational messages.

A log level or log severity indicates how important a log message is. It helps distinguish events quickly: check the severity first to decide whether to ignore it or respond immediately.

## Log events

These events contains the following:

* A log identifier.
* time and date stamp.
* A log level.
* A message detailing the reason for the event.

A log event is a single recorded occurrence from ImgArchive while it is running. Each event describes what happened at a specific point in time, how serious it is, and any details needed to understand or investigate it. Reviewing log events helps you confirm normal activity, identify warnings before they become failures, and diagnose errors when an operation does not complete as expected.

Use the event fields together: the timestamp shows when the event occurred, the identifier helps trace the source or operation, the log level indicates urgency, and the message explains the action, condition, or problem that was recorded.

### Log identifier

A log identifier is a number at the start of a log event that tells you how to interpret the entry. In ImgArchive it is used in two ways: execution identifiers, such as TRACE, FINE and INFO, show where the application is in its processing flow, while status identifiers, such as STATUS, SUMMARY, WARNING, ERROR and FATAL, describe the state or outcome of the operation. Use the identifier with the timestamp, log level and message to trace what ImgArchive was doing and decide whether the event is informational or requires action.

The identifier is a 32-bit number, and its structure depends on the log level:

* For TRACE, FINE and INFO levels, the log identifier combines the source file identifier with the source line number.
* For STATUS, SUMMARY, WARNING, ERROR and FATAL levels, the log identifier is a predefined number. These numbers are grouped by severity: STATUS and SUMMARY describe normal events, WARNING and ERROR describe abnormal events, and FATAL describes an error that stops the application.

### Time/Date stamp

A time/date stamp records exactly when a log event occurred. Use the timestamp to place events in sequence, compare log entries with user actions or system activity, and identify whether related warnings or errors happened before, during, or after an operation. When reviewing logs from different machines, check the time zone and system clock settings so that events are compared accurately.

### Log Levels

Log level sets how verbose messages in the log files are. The following levels are available, in order of increasing significance:

* **TRACE** – low, and the most detailed level. Use it when you need full visibility into ImgArchive. TRACE is very verbose and records nearly every action.
* **FINE** - debug level.
* **INFO** – indicates that an event occurred or ImgArchive changed state, for example, "Started processing an image." INFO should be purely informative and not required for routine monitoring.
* **STATUS** – indicates the status of an operation or that ImgArchive entered a state, for example, "Started processing a new batch with 342 images to complete."
* **SUMMARY** – a final report of what occurred during the last operation.
* **WARNING -** indicates an issue that prevents one or more functions from working correctly on an item.
* **ERROR** – indicates an error on processing an item.
* **FATAL** – indicates an unrecoverable event that forces the application to stop.

Default: SUMMARY

### Messages

A message is the human-readable part of a log event. It explains what ImgArchive was doing, what condition was detected, or why an operation succeeded, produced a warning, failed, or stopped. Use the message together with the log identifier, timestamp and log level to understand the context of the event and decide what action, if any, is needed.

## Log Outputs

The application logs to both a file and the console by default. You can suppress console output if unwanted. File and console log levels can be set independently.

## Setting Log level

This can be ... the environment variable SIA_LOGLEVEL

### Command Line

These are the options that relate to the logging functions. Logging message can go both to the log file and or the the console screen.

#### quiet

--quiet (-q) Requests that the SIA print only essential information while performing an operation. default = false

#### silent

--silent (-s) Suppresses all messages during run that are normally sent to the console. silent = false

#### File Log Level

--LogLevel (-l) The log level determines the granularity of the message that is logged, from fatal only (FATAL) to detailed debug (FINEST). The following values apply: SEVERE, WARNING, INFO, CONFIG, FINE, FINER, and FINEST. These log levels are hierarchically inclusive, which means that if you set a particular log level, such as INFO, the messages that have log levels above that level (SEVERE and WARNING) are also included. If you set the log level to the lowest level, FINEST, your output will include all the messages in the file. The log level can be set for both the console screen and the log file. The default setting is SUMMARY. default = "SUMMARY";

#### Console Level;