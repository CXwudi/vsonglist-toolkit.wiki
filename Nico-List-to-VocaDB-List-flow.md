Very easy:

``` text
Nicolist <- api call with custom sort order support
vocadbList = []
notFoundList = []

For (i in nicoList) {
	vocadbId <- findMapping(i)
	If (found) vocadbList += i
	Else notFoundList += i
}

Write(vocadbList)
Write(notFoundList)
```