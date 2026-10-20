## Common
Base url: **https://core.blaze.tech**  
Headers: `Authorization: Bearer <api token>`  

## Select
  
`POST <base>/datasets/<dataset id>/get`

Body:
```
{
  // filter
  "query": [
    {
      "name": <column name>,
      "value": <value to compare against>,
      "op": ("Eq" | "Neq" | "Lt" | ...)
    }
  ],
  // List of columns to return.
  "projectColumns": [<column name>, ...],
  "maxResults": <int>,
  "sorts": [
    {
      "columnName": <column name>,
      "direction": ("Ascending" | "Descending")
    }
  ]
}
```

Response: `[ <JSON>, ... ]`
  
## Select (Paginated)
  
`POST <base>/datasets/<dataset id>/get/paginated`
  
Body:
```
{
  <same as regular GET>,
  "pagination": {
    "maxCount": <page size>,
    "pageToken": <token representing page to return>,
    "returnTotalCount": <bool>
  }
}
```
  
Response:
```
{
  "data": <same as regular GET>,
  "pagination": {
    "totalCount": <total number of rows returned by query across all pages>,
    "previousPageToken": <token for previous page, if any>,
    "nextPageToken": <token for next page, if any>
  }
}
```
  
## Insert

`POST <base>/datasets/<dataset id>/insert`   
  
Query parameters:  
* [Optional] `externalAccountRowId`: row id of the account in the external `Accounts` table.  
  
Body: [JSON] Value to insert.  
  
Response: [JSON] Actual inserted value, including computed values.  
  
## Update
  
`POST <base>/datasets/<dataset id>/update`

Body:  
```
{
  "query": <same filter format as for select API>
  "value": <row with new values>,
  "upsert": <whether to insert the row if it doesn't exist>
}
```
  
Response: [JSON] Full updated row, including computed columns.  
  
## Delete
  
`POST <base>/datasets/<dataset id>/delete`

Body:  
```
{
  "query": <same filter format as for select API>
  "cascadeDeleteOptions": ("None", "Required", "All") - default: "None"
  "ignoreResult": <whether to not return the deleted rows>
}
```
  
**cascadeDeleteOptions**:  
* `Required` - Delete the links to the original rows that are required.  
* `All` - Delete all the links to the original rows, whether required or not.  
  
Response: [JSON] Deleted rows (if `ignoreResult` is false).  