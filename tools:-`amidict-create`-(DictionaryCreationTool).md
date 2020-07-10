# Dictionary creation using `amidict`

## Overview 

### purpose 
To create an AMI dictionary.

### description
An AMI dictionary is fundamentally a list of `term`s (words and phrases), with variants (synonyms, abbreviations) and annotations (links
to other resources, especially Wikidata). There are many ways for dictionary authors to select the terms, variants and annotate them ranging from typing on the commandline to searching Wikidata.

## context

Although `ami` and `amidict` are distributed in the same program (`ami3`) and use the `picocli` commandline they are separate and may use different mnemonics.  `amidict`  has several subcommands (`create`, `display`, `search` , etc.)
 
There are several `picocli` Options required to control the input and output and not many defaults. We may try to streamline this later.

## help
`amidict --help` or `amidict <subcommand> --help`

e.g. `amidict create --help`

## command

```
amidict <input and output> create <options>
```

### input and output options
The most important are:
* `--dictionary` . This is the name of the dictionary and occurs in its title attribute and filename:
e.g.
dictionary `drug.xml` starts:
```
<?xml version="1.0" encoding="UTF-8"?> 
  <dictionary title="drug" ...
```



## create from terms in commandline

```

### Java test

`org.contentmine.ami.tools.AMIDictionaryTest.testCreateWikipedia()`

```
	public void testCreateWikipedia() {
		String cmd = " "
				+ " -vvvv"
				+ " --dictionary myterpenes"
				+ " --directory=target/dictionary/create"
				+ " --inputname miniterpenes"
				+ " create"
				+ " --wikilinks wikidata wikipedia"
				+ " --terms thymol "
				+ " menthol borneol"
				+ " junkolol "
				+ " --informat list"
				+ " --outformats xml"		
				;
		AbstractAMIDictTool dictionaryTool = AMIDict.execute(DictionaryCreationTool.class, cmd);
	}
```
