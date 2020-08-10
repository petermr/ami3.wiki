# AMI word analysis

## WordCollectionFactory

### `List<String> transformWordStream(List<String> transformedWords)` (old version)
Takes token stream (as List) 
```
		AMIArgProcessor wordArgProcessor = (AMIArgProcessor) amiArgProcessor;
		if (amiArgProcessor.getChosenWordTypes().contains(AMIArgProcessor.ABBREVIATION)) {
			transformedWords = createAbbreviations(transformedWords);
		}
		if (amiArgProcessor.getChosenWordTypes().contains(AMIArgProcessor.CAPITALIZED)) {
			transformedWords = createCapitalized(transformedWords);
		} 
		if (amiArgProcessor.getWordCaseList().contains(AMIArgProcessor.IGNORE)) {
			transformedWords = toLowerCase(transformedWords);
		}
		List<WordSetWrapper> stopWordSetList = wordArgProcessor.getStopwordSetList();
		for (WordSetWrapper stopWordSet : stopWordSetList) {
			transformedWords = applyStopwordFilter(stopWordSet, transformedWords);
		}
		if (amiArgProcessor.getStemming()) {
			transformedWords = LuceneUtils.applyPorterStemming(transformedWords);
		}
		return transformedWords;
```
### `List<String> transformWordStream(AMIWordsTool wordsTool, List<String> transformedWords)` new version
as above but controlled by `picocli` options.
```
		if (wordsTool.isAbbreviation()) {
			transformedWords = createAbbreviations(transformedWords);
		}
		if (wordsTool.isCapital()) {
			transformedWords = createCapitalized(transformedWords);
		} 
		if (wordsTool.isIgnoreCase()) {
			transformedWords = toLowerCase(transformedWords);
		}
		List<WordSetWrapper> stopWordSetList = wordsTool.getStopWordsSetList();
		for (WordSetWrapper stopWordSet : stopWordSetList) {
			transformedWords = applyStopwordFilter(stopWordSet, transformedWords);
		}
		if (wordsTool.isStemming()) {
			transformedWords = LuceneUtils.applyPorterStemming(transformedWords);
		}
		return transformedWords;
	}
```