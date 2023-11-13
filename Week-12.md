# 11/13/23
* files are not "deleted", just given indication that they are deleted (_), now able to be overwritten. then becomes orphan file
* locate orphan file by signature through "carving"
* DF covers intelligence gathering aspect of cybersecurity (passive offense)

## Digital Investigation Concepts
* 1) system preservation: dont modify any data.
* 2) evidence searching phase: evidence to support or refute hypothesis about incident
* 3) event reconstruction phase: use evidence to determine what happened in the system

## Preservation
* make copies of data: if 1 piece of information changes, everything changes (entire hash value is updated) so...
* record hashes of important files
* use write-blocking device
* minimize files created during analysis (be non invasive), LOG IT)

## Searching
* determine what you are looking for and where you expect to find it
* keywords, names, temporal data

## Reconstruction
* determine events that occured in a system
* motivation, plots, accessed dates

## General Principals
* Isolation: isolate an analyzed system
* Correlation: all logged data needs to match. Even if one data source is changed, multiple data sources state otherwise and an abnormality can be recorded due to correlation
* Logging: in case a system is changed due to your actions during live analysis

* imaging = exact copy of a disk
