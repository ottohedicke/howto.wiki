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

**Achtung:** Mit dieser Methode ist es möglich mehrere Versandmeldungen in einem POST-Request zu übermitteln.


***


**Abruf aller Shipments:**
```http
GET https://api.otto.market/v1/shipments
```

***

**Shipments direkt über `carrier` und `trackingNumber` (ohne "") abrufen:**
```http
GET https://api.otto.market/v1/shipments/shipments/carriers/"carrier"/trackingnumbers/"trackingNumber"
```

***

**Shipments direkt über `shipmentId` (ohne "") abrufen:**
```http
GET https://api.otto.market/v1/shipments/shipments/"shipmentId"
```

***

**Shipments können im Nachgang noch aktualisiert werden. Dafür stehen, ähnlich wie beim Abruf, zwei Möglichkeiten zur Verfügung:**

1. Shipment direkt über `carrier` und `trackingNumber` (ohne "") aktualisieren:
```http
POST https://api.otto.market/v1/shipments/shipments/carriers/"carrier"/trackingnumbers/"trackingNumber"
```

2. Shipment direkt über `shipmentId` (ohne "") aktualisieren:
```http
POST https://api.otto.market/v1/shipments/shipments/"shipmentId"
```

***

Mehr Informationen finden Sie in unserer API-Dokumentation: https://api.otto.market/docs/06_Shipments/v1/shipment-interface.html

Validierung und Prüfung der Sendungsdaten
Übermittlung von mehreren Aufträgen in einer Sendung