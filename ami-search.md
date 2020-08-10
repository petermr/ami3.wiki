# ami search 

support material for `ami search`.

Currently moving from `oldstyle` (`SearchArgProcessor`) to `AMISearchTool`.

The first part of this page is `picocli` commands which "run". 
(beneath the surface `oldstyle` passes commands to `SearchArgProcessor` but later will go direct to `AMISearchTool`).

## `picocli` 2020-08-10
```

ami search --help
Usage: ami search [OPTIONS]
Description
===========
Searches text (and maybe SVG).
Options
=======
      --dictionary=<dictionaryList>...
                         symbolic names of builtin dictionaries (likely to be obsoleted). Good values are (country, disease,
                           funders)
      --dictionarySuffix=<dictionarySuffix>
                         suffix for search dictionary
                           Default: xml
      --dictionaryTop=<dictionaryTopList>
                          local dictionary home directory
  -h, --help             Show this help message and exit.
      --ignorePlugins=<ignorePluginList>...
                          list of plugins to skip (mainly for debugging)
                           Default: []
      --no-oldstyle      (A) use oldstyle style of processing (project based) for unconverted tools; new style is per
                           tree
      --stripNumbers     Strip numbers from words
  -V, --version          Print version information and exit.
      --wikidataBiblio    lookup wikidata biblographic object
      --wordCount=<wordCountRange>
                         count range for words for frequencies (comma-separated); null
                           Default: (20,1000000)
      --wordLength=<wordLengthRange>
                         length range for words for wordlengths (comma-separated); null
                           Default: (1,20)
```

## dictionary
Searches use dictionaries
usage
```
ami -p <project> search --dictionary <dict1> <dict2> ...
```


The dictionaries are addressed in several ways

### local dictionary

### relative or absolute filename

### builtin 

### URL-based
 
<hr/>
For developers
<hr/>

### stack
