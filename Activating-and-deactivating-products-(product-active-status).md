Read the active status of your product variations. The total number of results could be limited by specifying query parameters. Generally the resulting active status values will be paginated. The default page length is 100 active status entries per response, also the page size limit. The links specified in the result can be used to page through the total result space:
```http
GET /v2/products/active-status
```

Update the active status of your product variations and get a process-id to query the results:
```http
POST /v2/products/active-status
```

Read the active status of a single product variation:
```http
GET /v2/products/{sku}/active-status
```

***


**How are products activated and deactivated?**

Example POST-Request to activate a sku.
```JSON
{
  "status": [
    {
      "sku": "82388894-5883-488",
      "active": true
    }
  ]
}
```

Example POST-Request to deactivate a sku.
```JSON
{
  "status": [
    {
      "sku": "82388894-5883-488",
      "active": false
    }
  ]
}
```
at this endpoint

```http
POST /v2/products/{sku}/active-status
```

***

Read more about this in the API-documentation: https://api.otto.market/docs/03_Products/v2/products-interface.html#/