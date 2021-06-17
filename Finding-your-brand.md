To retreive the brand list please use the following GET request:

```http
GET https://api.otto.market/v2/products/categories
```

The response to this will look anything like this but much longer:

```JSON
{
  "categoryGroups": [
    {
      "categoryGroup": "string",
      "categories": "Farbe",
      "variationThemes": [
        "string"
      ],
      "title": "string",
      "attributes": [
        {
          "name": "Durchmesser",
          "attributeGroup": "Maße & Gewicht",
          "type": "FLOAT",
          "multiValue": true,
          "unit": "cm",
          "unitDisplayName": "Zentimeter",
          "allowedValues": "natur bunt grau ...",
          "featureRelevance": "FILTER",
          "relatedMediaAssets": [
            "string"
          ],
          "relevance": "HIGH",
          "description": "some textual description",
          "exampleValues": "Edelstahl Aluminium Stahl",
          "recommendedValues": "modern klassisch Landhaus Vintage",
          "reference": "http://wikipedia.de/something"
        }
      ],
      "lastModified": "2019-06-18T06:12:36.123+02:00",
      "additionalRequirements": [
        {
          "name": "normPriceInfo",
          "jsonPath": "$.productVariations[*].pricing.normPriceInfo",
          "description": "Die Produktkategorie fällt unter die Preisangabenverordnung, weshalb ein Grundpreis angegeben werden muss.",
          "reference": "https://public-docs.live.api.otto.market/Products/v1/products-interface.html",
          "condition": {
            "name": "string",
            "jsonPath": "string",
            "value": "string"
          },
          "featureRelevance": [
            "LEGAL"
          ]
        }
      ]
    }
  ],
  "links": [
    {
      "rel": "self",
      "href": ".../products?page=0&limit=100"
    }
  ]
}
```

**Attention:** The default length is 100 product categories. By setting a limit you´re able to fetch up to 2000 product categories per request.

***

**The brand of your product is not yet available at OTTO?**  
When maintaining the basic data of a new product, you can create the new brand directly yourself.

Please read our article in the Helpdesk on how to create a new brand:
https://account.otto.market/s/article/Markenanlage

