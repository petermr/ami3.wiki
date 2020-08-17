# Validating AMI dictionaries

## syntax and output

The dictionary is referred to by its name (`--dictionary`) and its location (`--directory`)

validation uses `amidict display` (this is not obvious and we may change it later).
```
$ amidict --dictionary country --directory /Users/pm286/projects/openVirus/dictionaries/country display --validate
```
output
```
Generic values (DictionaryDisplayTool)
================================
-v to see generic values

Specific values (DictionaryDisplayTool)
================================
--testString        : d      null
--wikilinks         : d [Lorg.contentmine.ami.tools.AbstractAMIDictTool$WikiLink;@4c1f22f3
--fields            : d        []
--files             : d        []
--maxEntries        : d         3
--remote            : d [https://github.com/petermr/dictionary]
--suffix            : d       xml
--validate          : m      true
--help              : d     false
--version           : d     false
--dictionary        : d [country]
--directory         : d /Users/pm286/projects/openVirus/dictionaries/country


Dictionary: null   // PMR, I think this is a software bug

entries: 263       // dictionary has 263 entries
dictionary: null
    Afghanistan
**** Afghanistan: unknown attributes _p297_country wikidataURL wikipediaURL.  // these messages are software bugs, ignore
    Albania
**** Albania: unknown attributes _p297_country wikidataURL wikipediaURL
    Algeria
**** Algeria: unknown attributes _p297_country wikidataURL wikipediaURL
    ....
pm286macbook:ami3 pm286$ 
```

