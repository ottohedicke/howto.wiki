This endpoint should be used to create a shipment with a list of position items. It confirms that the position items in the list have been handed over to the carrier for final delivery to the customer. At this point, the position items are marked with the state ''SENT'' in OTTO Market. This is the trigger for the generation of a purchase receipt.

```http
POST https://api.otto.market/v1/shipments
```

Example POST-Request:

```JSON
{
  "trackingKey": {
    "carrier": "HERMES",
    "trackingNumber": "H1234567890123456789"
  },
  "shipDate": "2019-10-11T07:49:12.642Z",
  "shipFromAddress": {
    "city": "Dresden",
    "countryCode": "DEU",
    "zipCode": "01067"
  },
  "positionItems": [
    {
      "positionItemId": "b01b8ad2-a49c-47fc-8ade-8629ec000020",
      "salesOrderId": "bf43d748-f13d-49ca-b2e2-1824e9000021",
      "returnTrackingKey": {
        "carrier": "DHL",
        "trackingNumber": "577546565072"
      }
    },
    {
      "positionItemId": "b01b8ad2-a49c-47fc-8ade-8629ec000022",
      "salesOrderId": "bf43d748-f13d-49ca-b2e2-1824e9000021",
      "returnTrackingKey": {
        "carrier": "DHL",
        "trackingNumber": "577546565072"
      }
    }
  ]
}
```

**Attention:** It´s possible to send multiple shipments at once with a single POST-Request.


***


**Retreive all shipments:**
```http
GET https://api.otto.market/v1/shipments
```

***

**Retreive a specific shipment directly using `carrier` and `trackingNumber` (with out ""):**
```http
GET https://api.otto.market/v1/shipments/shipments/carriers/"carrier"/trackingnumbers/"trackingNumber"
```

***
**Retreive a specific shipment directly using `shipmentId` (with out ""):**
```http
GET https://api.otto.market/v1/shipments/shipments/"shipmentId"
```

***

**Shipments can be updated after you send them. There are two options how to dot that which should be familiar by now if you read the guide above:**

1. Update a single shipment directly using `carrier` and `trackingNumber` (with out ""):
```http
POST https://api.otto.market/v1/shipments/shipments/carriers/"carrier"/trackingnumbers/"trackingNumber"
```

2. Update a specific shipment directly using `shipmentId` (with out ""):
```http
POST https://api.otto.market/v1/shipments/shipments/"shipmentId"
```

***

Find more about shipments here: https://api.otto.market/docs/06_Shipments/v1/shipment-interface.html

**WIP:**  
Validierung und Prüfung der Sendungsdaten  
Übermittlung von mehreren Aufträgen in einer Sendung