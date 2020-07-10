# amidict

## overview

`amidict` is a command for creating, modifying or analyzing dictionaries. To *use* the dictionaries in searching,
use:
`ami ... search --dictionary <dict1> [<dict2>...]n 

`amidict` is a wrapper command that runs `AMIDict.java` . It directly calls `main` in 
`org.contentmine.ami.tools.AMIDict`, then `picocli` system of parsing commandlines, and then the appropriate
subcommands through subclasses of `AbstractAMITool`.

see: `org.contentmine.ami.tools/`
`AMIDict.java` and `AbstractAMIDictTool.java`

and subcommands in 

`org.contentmine.ami.tools.dictionary/`

## intended uses

Generally `amidict` will be called once to create a dictionary and then at irregular intervals to update it and annotate it.
It does not directly interface with the `ami` system of chainable commands.

## amidict picocli

**Created 2020-07-09  by `amidict --help`**

### usage and options
Note. These options are needed for the subcommands

```
Usage: amidict [OPTIONS] COMMAND

`amidict` is a command suite for managing dictionary:

Parameters:
===========
      [@<filename>...]   One or more argument files containing options.
Options:
========
  -d, --dictionary=<dictionaryList>...
                         input or output dictionary name/s. for 'create' must be singular; when 'display' or
                           'translate', any number. Names should be lowercase, unique. [a-z][a-z0-9._]. Dots can be
                           used to structure dictionaries intodirectories. Dictionary names are relative to
                           'directory'. If <directory> is absent then dictionary names are absolute.
      --directory=<directory>
                         top directory containing dictionary/s. Subdirectories will use structured names (NYI). Thus
                           dictionary 'animals' is found in '<directory>/animals.xml', while 'plants.parts' is found in
                           <directory>/plants/parts.xml. Required for relative dictionary names.
  -h, --help             Show this help message and exit.
  -V, --version          Print version information and exit.
General Options:
  -i, --input=FILE       Input filename, containing input for dictionary. its basename becomes the inputname
  -n, --inputname=PATH   User's basename for inputfiles (e.g. foo/bar/<basename>.txt). The default name for the
                           dictionary; required for 'terms`
  -L, --inputnamelist=PATH...
                         List of inputnames; will iterate over them, essentially compressing multiple commands into
                           one. Experimental.
Logging Options:
  -v, --verbose          Specify multiple -v options to increase verbosity. For example, `-v -v -v` or `-vvv`. We map
                           ERROR or WARN -> 0 (i.e. always print), INFO -> 1(-v), DEBUG->2 (-vv)
      --log4j=(CLASS LEVEL)...
                         Customize logging configuration. Format: <classname> <level>; sets logging level of class, e.
                           g.
                          org.contentmine.ami.lookups.WikipediaDictionary INFO
Commands:
=========
  create     creates dictionaries from text, Wikimedia, etc..
  display    Displays AMI dictionaries. (Under Development)
  search     searches within dictionaries
  translate  translates dictionaries between formats
