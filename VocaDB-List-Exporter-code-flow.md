Very easy:

input:

1. `listId`
2. `sort` <- optional, sort preference

flow:

```
json <- GET (iterative) /api/songLists/{listId}/songs

output <- map each item in json into format {id, note}
```

output: `output` <- list of (`songId`, `note`)