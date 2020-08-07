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

## examples
Typical ami CTree below (in `src/test/resources/ami/battery10`). It is "snipped" (`===` into separate chunks, all of which could be `summary`-ized.

```
PMC3893646/
├── eupmc_result.json
===
├── fulltext.pdf
===
├── fulltext.xml
===
├── pdfimages
│   ├── image.2.2.304_553.69_273
│   │   ├── image.2.2.304_553
│   │   │   ├── image.2.2.304_553
│   │   │   │   └── hocr
===................................. OCR from image
│   │   │   │       ├── hocr.html
===................................. OCR from image (probably best)
│   │   │   │       └── hocr.svg
===................................. raw image
│   │   │   └── image.2.2.304_553.png 
│   │   ├── images.html
│   │   ├── octree
│   │   │   ├── binary.png
===................................. colour channels for image
│   │   │   ├── channel.07a957.png
...
│   │   │   ├── channel.fcfcfc.png
│   │   │   ├── channels.html.       ... browse
│   │   │   ├── histogram.svg
│   │   │   └── octree.png
│   │   ├── raw
│   │   │   └── hocr
│   │   ├── raw.annot.html
│   │   ├── raw.png
│   │   └── raw_o8.png
...
│   └── images.html
├── results
│   ├── search
│   │   ├── country
===................................. ami search results (entity in context)
│   │   │   └── results.xml
│   │   ├── elements
│   │   │   └── results.xml
│   │   └── funders
│   │       └── results.xml
===................................ word frequencies
│   └── word
│       └── frequencies
│           ├── results.html
│           └── results.xml
===................................ fulltext in HTML
├── scholarly.html
├── search.country.count.xml       .... probably obsolete
├── search.country.snippets.xml
├── search.elements.count.xml
├── search.elements.snippets.xml
├── search.funders.count.xml
├── search.funders.snippets.xml
├── sections
===................................ bibliography
│   ├── 0_front
│   │   ├── 0_journal-meta
│   │   │   ├── 0_journal-id.xml
│   │   │   ├── 1_journal-id.xml
│   │   │   ├── 2_journal-title-group.xml
│   │   │   ├── 3_issn.xml
│   │   │   └── 4_publisher.xml
│   │   └── 1_article-meta
│   │       ├── 0_article-id.xml
│   │       ├── 10_elocation-id.xml
│   │       ├── 11_history.xml
│   │       ├── 12_permissions.xml
│   │       ├── 13_abstract.xml
│   │       ├── 1_article-id.xml
│   │       ├── 2_article-id.xml
│   │       ├── 3_article-categories.xml
│   │       ├── 4_title-group.xml
│   │       ├── 5_contrib-group.xml
│   │       ├── 6_author-notes.xml
│   │       ├── 7_pub-date.xml
│   │       ├── 8_pub-date.xml
│   │       └── 9_volume.xml
===................................ body (sections mainly as HTML) can be snipped anywhere
│   ├── 1_body
│   │   ├── 0_p.xml
│   │   ├── 1_p.xml
│   │   ├── 2_p.xml
===
│   │   ├── 3_results
│   │   │   ├── 0_title.xml
│   │   │   ├── 1_p.xml
│   │   │   ├── 2_p.xml
│   │   │   └── 3_p.xml
===
│   │   ├── 4_discussion
│   │   │   ├── 0_title.xml
│   │   │   ├── 1_p.xml
│   │   │   ├── 2_p.xml
│   │   │   ├── 3_p.xml
│   │   │   ├── 4_p.xml
│   │   │   ├── 5_p.xml
│   │   │   └── 6_p.xml
===................................ lower levels not consistently named
│   │   ├── 5_methods
│   │   │   ├── 0_title.xml
│   │   │   ├── 1_material_and_synthesis
│   │   │   │   ├── 0_title.xml
│   │   │   │   └── 1_p.xml
│   │   │   ├── 2_material_characterization
│   │   │   │   ├── 0_title.xml
│   │   │   │   └── 1_p.xml
│   │   │   └── 3_electrochemical_measureme
│   │   │       ├── 0_title.xml
│   │   │       └── 1_p.xml
===
│   │   ├── 6_author_contributions
│   │   │   ├── 0_title.xml
│   │   │   └── 1_p.xml
===
│   │   └── 7_supplementary_material
│   │       └── 0_title.xml
===................................ backmatter 
│   ├── 2_back
===................................ acknowledgements
│   │   ├── 0_ack.xml
===................................ references
│   │   └── 1_ref-list
│   │       ├── 0_ref.xml
│   │       ├── 10_ref.xml
...
│   │       └── 9_ref.xml
===................................ original container of tables, figures, supplementary
│   ├── 3_floats-group
│   │   └── 6_supplementary-material.xml
===................................ figure captions
│   ├── figures
│   │   ├── figure_1.html
│   │   ├── figure_1.xml
...
│   │   ├── figure_6.html
│   │   ├── figure_6.xml
│   │   └── summary.html
│   └── supplementary
│       ├── summary.html
│       ├── supplementary_6.html
│       └── supplementary_6.xml
===................................ text and images from PDF
├── svg
│   ├── fulltext-page.0.svg
...
│   └── fulltext-page.6.svg
├── word.frequencies.count.xml      ... OBSOLETE?
└── word.frequencies.snippets.xml

67 directories, 237 files
pm286macbook:battery10 pm286$ 
```




