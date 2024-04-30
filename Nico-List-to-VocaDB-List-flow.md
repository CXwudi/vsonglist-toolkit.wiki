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
```

output:

1. `vocadbList`: list of found entry, that is a pair of (`vocadb entry id`, `note`)
2. `notFoundList`: list of nico nico videos that not recorded in VocaDB, that each is a pair of (`niconico entry id`, `note`)
