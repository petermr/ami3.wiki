#ami clean

Cleans `ami` CProject (deletes files).

## picocli help 2020-08-01
```
Usage: ami clean [OPTIONS] <files>...
Description
===========
Cleans specific files or directories in project.
Accepts explicit paths or regular expressions.
ami clean -p /Users/pm286/workspace/tigr2ess --dir results cooccurrence
    deletes subdirectories results/ and cooccurrence/ in projcts tigr2ess
ami clean -p /Users/pm286/workspace/tigr2ess --file commonest.dataTables.html\
           count.dataTables.html entries.dataTables.html full.dataTables.html
    deletes 4 files by name

Parameters
=========
*     <files>...   Files to delete. Glob patterns are supported.
Options
=======
  -h, --help       Show this help message and exit.
  -V, --version    Print version information and exit.
```
