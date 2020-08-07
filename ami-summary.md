# ami summary

Aggregates files in the CProject hypertree into a toplevel tree. Useful for collecting all sections of a given type in one place.

## picocli
```
ami summary --help
Usage: ami summary [OPTIONS]
Description
===========
Summarizes the CTree files into a single toplevel CProject directory tree.Used to be hardcoded , but now can be
controlled by glob
Options
=======
      --dictionary=<dictionaryList>...
                  dictionaries to summarize. Probably OBSOLETE
                    Default: []
      --gene[=<geneList>...]
                  genes to summarize. OBSOLETE
                    Default: human
      --glob=<globList>[,<globList>...]
                  files to summarize (as glob)
                    Default: []
  -h, --help      Show this help message and exit.
      --output-types=<outputTypes>...
                  output type/s. Not sure how useful this is. `table` creates a CSV table
                    Default: []
      --species[=<speciesList>...]
                  species to summarize. OBSOLETE
                    Default: binomial
  -V, --version   Print version information and exit.
      --word      analyze word frequencies. Probably OBSOLETE.
```
