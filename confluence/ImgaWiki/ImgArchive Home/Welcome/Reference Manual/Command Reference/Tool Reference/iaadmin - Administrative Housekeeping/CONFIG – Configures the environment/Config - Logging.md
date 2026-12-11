# Config - Logging

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/1924661264/Config+-+Logging>

* * *

LogLevel  
This is used to set the logging level that the ImgArchive applications log to the system log file. This enables the create of a log that itemises the progress of the application during performing particular tasks. The degree of logging will depend on the log level selected using this option.

admin config –logging LogLevel=<TRACE | FINE | INFO | STATUS | SUMMARY

| WARNING | ERROR | FATAL>

ConsoleLevel  
The application will normally log progress to the screen this can be controlled by this option.

admin config –logging ConsoleLevel=<TRACE | FINE | INFO | STATUS | SUMMARY

| WARNING | ERROR | FATAL>

LogPath

admin config –logging LogPath=<path>