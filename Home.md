_Download the latest binary version [here](https://github.com/OmnipotentOwl/PAM2FASAMS/releases/latest)_
## Overview
PAM2FASAMS is a file conversion utility for Florida PAM 155-2 to FASAMS System. Built on .Net 4.6.1 and targeted at Windows 10 this utility is designed for single user use and does not handle multiple simultaneous operations.

## How to use
Normal operation mode:
```
PAM2FASAMS.exe run [OPTIONS]
-b, --batch        (Default: false) Run utility in batch mode for a directory
-d, --directory    Directory for batch mode
-t, --type         PAM file type
-i, --input        Input file to be processed.
-o, --output       Output file to be generated.
--verbose          (Default: false) Prints all messages to standard output.
--help             Display help screen.
--version          Display version information.
```
When running in batch mode only the directory needs to be specified as the application will loop through all files in the directory.

Admin operation mode:
```
PAM2FASAMS.exe admin [OPTIONS]
-d, --directory    Required. Directory for operation
-t, --type         Required. Administrative task type. (Type Options: DUMP_DB, LOAD_DB, LOAD_FILE)
--verbose          (Default: false) Prints all messages to standard output.
--help             Display help screen.
--version          Display version information.
```

## Reference Documents
[Documentation for PAM 155-2 v12](http://www.myflfamilies.com/service-programs/substance-abuse/pamphlet-155-2-v12)

[Documentation for FASAMS](http://www.myflfamilies.com/service-programs/substance-abuse/fasams)
## License

[The PAM2FASAMS utility uses the MIT License.](LICENSE.md)

[*Back to top*](#header1)