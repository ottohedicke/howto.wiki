After you have sent the product to the customer, but the customer has unfortunately decided not to keep it, the returns interface endpoint allows you to process your returns. Normally you´ll accept a return which triggers the process resulting in the customer getting his or her refund.

## How do I retreive a list of announced returns for processing?

The items will be sorted on status modified time in reverse chronological order. Additionally we provide cursor based pagination via next link.  
This endpoint is limited to at max 50 results per page

Use the following request-formula:

```http
GET /v2/returns
```
and you´ll receive a response body that looks something like this:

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

## How do I accept a return?

Keep in mind that you´re not able to reject an already accepted return afterwards.

Use the following endpoint for your POST request:

```http
POST /v2/returns/acceptance
```

with a request-body something like this - don´t forget to add a condition).

We expect the following values for the condition:

* **A** for "in original packaging"
* **B** for "in mint condition"
* **C** for "slightly used"
* **D** for "heavily used"
* **E** for "mistake (Delivery incomplete, not available,...)"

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

## Rejecting returns

In the rare case (e.g. if the return does not correspond to the correct article) that you do not want to accept a return, you also have the option to reject the return. In this case we would like to receive a reason in addition to the condition of the return. However, if changed your mind about a rejected return, it´s still possible to accept a return later on even if you´ve rejected it in the first place.

Rejecting works very similar to accepting returns with some minor differences.

Use the following endpoint for your POST request:

```http
POST /v2/returns/rejection
```

and the request body should look like the following - don´t forget to add a reason.
Reject reason is a free text where you can tell us why you are rejecting the return. This will help us understand and if possible, reduce "bad" returns.
Some examples of return reasons could be "Not my product", "Returned later than is allowed to", "Possible fraud", "Non-returnable item" etc."

```
{
  "positionItems": [
    {
      "positionItemId": "942e2a36-9112-444e-92e3-3bc3cd93011",
      "salesOrderId": "7423afd2-e7ab-4bae-ac30-048b7c0346c1",
      "condition": "A",
      "reason": "bad quality"
    }
  ]
}
```

## Possible Response Codes

`200` OK  
`400` Bad Request  
`401` Unauthorized to access  
`404` Item not found

## What do errors look like?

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
