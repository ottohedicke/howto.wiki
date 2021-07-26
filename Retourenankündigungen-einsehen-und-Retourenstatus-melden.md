After you have sent the product to the customer, but the customer has unfortunately decided not to keep it, this Returns Interface allows you to report the return.

In principle, you will accept a return, so that we can trigger the customer payment immediately. It would be great if you would also inform us about the condition of the return.

In the rare case (e.g. if the return does not correspond to the correct article) that you do not want to accept a return, you also have the option to reject the return. In this case we would like to receive a reason in addition to the condition of the return.

Reject reason is a free text where you can tell us why you are rejecting the return. This will help us understand and if possible, reduce "bad" returns.
Some examples of return reasons could be "Not my product", "Returned later than is allowed to", "Possible fraud", "Non-returnable item" etc."

We expect the following values for the condition:

A for "in original packaging"
B for "in mint condition"
C for "slightly used"
D for "heavily used"
E for "mistake (Delivery incomplete, not available,...)"
If you have already accepted a return, it cannot be rejected again afterwards. However, if you feel you have changed your mind about a rejected return, you still have the option to accept the return afterwards.

```http
GET /v2/returns
```

```JSON
{
  "positionItems": [
    {
      "positionItemId": "7423afd2-e7ab-4bae-ac30-048b7c0346c1",
      "salesOrderId": "7423afd2-e7ab-4bae-ac30-048b7c0346c1",
      "status": "Misdirected|Announced",
      "occurredTime": {},
      "details": {}
    }
  ],
  "links": [
    {
      "href": "/v2/returns?status=Misdirected",
      "rel": "next"
    }
  ]
}
```

```JSON
{
  "errors": [
    {
      "path": "/v2/returns/rejection | /v2/returns/acceptance",
      "title": "Error message with positionItemId",
      "code": "422|401|413|400",
      "detail": "details of error with positionItemId",
      "logref": "positionItemId"
    }
  ]
}
```
```http
POST /v2/returns/acceptance
```

```JSON
{
  "positionItems": [
    {
      "positionItemId": "942e2a36-9112-444e-92e3-3bc3cd93011",
      "salesOrderId": "7423afd2-e7ab-4bae-ac30-048b7c0346c1",
      "condition": "A"
    }
  ]
}
```

Possible Response Codes

`200` OK  
`400` Bad Request  
`401` Unauthorized to access  
`404` Item not found
