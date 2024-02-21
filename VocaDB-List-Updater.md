Very easy too:

input:
1. `list` <- list of (`songId`, `note`)
2. `listId`

flow:

```
json <- GET /api/songLists/:listId/for-edit

listJson <- map each item in list into format 
{
   "notes": note,
   "order": <auto generated>,
   "song": {
      "id": id
    }
}

json[songLinks] = listJson

POST /api/songLists
```