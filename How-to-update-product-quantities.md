To update the available quantity for your SKU´s you need to post to the following URL:

```http
POST https://api.otto.market/v2/quantities
```

Using the same pattern as shown in this example for updating a single SKU:

```JSON
[
  {
    "lastModified": "2018-12-19T10:00:15.513+0000",
    "quantity": 123,
    "sku": "123456789ABCDE"
  }
]
```


It´s also possible to update more then one SKU with one POST-Request as long as all SKU´s are within curly brackets and divided by commas.
This way it is possible to update **up to 200 SKU´s with one POST-request**:

```JSON
[
  {
    "lastModified": "2018-12-19T10:00:15.513+0000",
    "quantity": 1,
    "sku": "firstSKU"
  },
  {
    "lastModified": "2018-12-19T10:00:15.513+0000",
    "quantity": 2,
    "sku": "secondSKU"
  },
  {
    "lastModified": "2018-12-19T10:00:15.513+0000",
    "quantity": 3,
    "sku": "thirdSKU"
  }
]
```