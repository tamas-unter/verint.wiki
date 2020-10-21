# List of functions
## Unzip-AllRecursively
In the current folder, locates all ZIP files and extracts them. If there is a ZIP inside the archive, then it will be also extracted.
### Parameters: none
## Unzip-Silos
Used for SET exports: instead of unzipping to the current folder, a new folder is created (having the ZIP name) and all content is extracted to there avoiding overwriting or skipping.
### Parameters: none
## Filter-ErrorsInLog
Considering the files in the pipeline, all entries having "E"rror or "W"arning category will be filtered.
### Parameters: $filter = "WE"
a set of characters to be included in the filtering. For errors only, use "E"
## Collect-Hits
From the files in pipeline, a regex match is performed. The output is a hashtable of the groups only - provided that the groups are properly identified. The first column is the timestamp always
### Parameters:
- $regex - a filter having at least one group enclosed by parentheses
- $output - an array of strings for the column names
## Get-WFOVersion
Provided that the current folder contains a Conf folder (at any depth), it would return the WFO + HFR version string e.g. "15.2 HFR7"
## Get-ComponentVersion
Provided that the current folder contains a Conf folder (at any depth), it returns a hashtable of the hotfixes
### Parameters
- $regex - for filtering the component name
## Select-TimeRange
Using the current folder's log files, it will provide a list of files that would cover the given time range
### Parameters
- $start string in HH:MM format
- $end string in HH:MM format
## Get-Timestamp
(internally used to convert the time stamp into a DateTime object.)
## Get-Alarms
From the files in pipeline, it will return a hashtable of alarms with their parameters. it is optimized for RIS - other logs may not be parsed correctly
## Get-RISHostname
Provided that the current folder contains a Conf folder (at any depth), it returns (a list of) RIS servers hostname
## Get-AssociatedRecorderIdsByRISHostname
Provided that the current folder contains a Conf folder (at any depth), a list of recorders is provided based on the RIS hostname
### Parameters
- $host - the RIS host name
## Get-ServerByRoleId
## Get-HostnameBySerial
## Get-HostnameByInum
## Get-PathFromInum
Provided that the current folder contains a Conf folder (at any depth), A full path is returned for the given INUM
### Parameters
- $inum
## Get-ProcessNames
Lists the process names found in the log(s) on the pipeline
## Extract-RISProcesses
Creates separate files under a newly created **_processes** folder
### Parameters
- $proc - list of processes
## Parse-VersionReport
Provided that the current folder has a single Version Report csv, the output is a hashtable, filtered by component name
### Parameters
- $comp - component name regex
## Extract-LineRange
## Get-RISRedundancyStatus
Provides a list of status by the Primary instance. logs in pipeline **must** be from the primary.
## List-SessionsForContact
Using the logs in the pipeline, it enumerates all session ID-s found in the given contact
## Get-GapsInLogs
Identifies significant gaps between log entries. The output is the timestamp vs. gap length
### Parameters
- $ticks - hundredths of milliseconds, default is 1000000