Very easy:

input:
1. `nicoListId`
2. custom sort order (optional)

flow:

``` text
Nicolist <- api call against `nicoListId` with custom sort order
vocadbList = []
notFoundList = []

For (i in nicoList) {
	vocadbId <- findMappingWithCaching(i)
	If (found) vocadbList += i
	Else notFoundList += i
}

Write(vocadbList)
Write(notFoundList)
```