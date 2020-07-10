# Dictionary creation using `amidict`

There are several Options required to control the input and output and not many defaults. We may try to streamline this later

## help
```
amidict --help
```
or
```
amidict <subcommand> --help
```
e.g.
```
amidict create --help
```
## command

```
amidict <input and output> create <options>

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
