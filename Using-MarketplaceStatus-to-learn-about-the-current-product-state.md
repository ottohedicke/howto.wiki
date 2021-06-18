Read the marketplace status for your product varations. The total number of results could be limited by specifying query parameters. Generally the resulting marketplace status values will be paginated. The default page length is 100 product variations per response, also the page size limit. The links specified in the result can be used to page through the total result space:
```http
GET /v2/products/marketplace-status
```

Read the marketplace status for a single product varation:
```http
GET /v2/products/{sku}/marketplace-status
```

***
Available marketplace status are
* `PENDING`
* `ONLINE`
* `RESTRICTED`
* `REJECTED`
* `INACTIVE`

***
Example-Response:
```JSON
{
  "sku": "82388894-5883-488",
  "status": "RESTRICTED",
  "errors": [
    {
      "code": "800020 - PRODUCTDATASHEET_MISSING",
      "title": "Das Produktdatenblatt fehlt."
    }
  ],
  "links": [
    {
      "rel": "shop",
      "href": "https://www.otto.de/p/myProduct"
    }
  ],
  "lastModified": "2019-12-20T05:54:59.104+0200"
}
```