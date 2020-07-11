# Dictionary creation using `amidict`

## Overview 

### purpose 
To create an AMI dictionary.

### description
An AMI dictionary is fundamentally a list of `term`s (words and phrases), with variants (synonyms, abbreviations) and annotations (links
to other resources, especially Wikidata). There are many ways for dictionary authors to select the terms, variants and annotate them ranging from typing on the commandline to searching Wikidata.

## context

see [amidict](./tools:-amidict.md) for relation to `amidict` and general commands.

## help
`amidict --help` or `amidict <subcommand> --help`

e.g. `amidict create --help

## command

```
amidict <input and output> create <options>
```

## input and output options
The most important are:
### `--dictionary` . 
This is the name of the dictionary and occurs in its title attribute and filename.

e.g.
```
--dictionary drug
```
creates or reads a dictionary file `drug.xml` which starts:
```
<?xml version="1.0" encoding="UTF-8"?> 
  <dictionary title="drug" ...
```
If the filename is changed then an error will be thrown. Note that names must start with a letter and not contain spaces, or non-alphanumeric characters `[a-z0-9_]` are allowed. 

### 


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
