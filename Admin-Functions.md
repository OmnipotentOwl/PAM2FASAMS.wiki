## Overview
The following examples document how to run certain administrative tasks on the utilities internal database.

> Note: DUMP_DB and LOAD_DB are not yet implemented by the utility.
### Examples
Preloading data into the utility database
```
PAM2FASAMS.exe admin -t LOAD_FILE -d .\Preload
```
Exporting SQLite DB before updating application
```
PAM2FASAMS.exe admin -t DUMP_DB -d .\Export
```
Restoring SQLite DB after updating application
```
PAM2FASAMS.exe admin -t LOAD_DB -d .\Backup
```