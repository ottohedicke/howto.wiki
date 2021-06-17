Get all the items filtered on return status

```http
GET
/v2/returns
```

Accept the return for a sent position item (up to 200 items per request)

```http
POST
/v2/returns/acceptance
```

Reject the return for a sent position item (up to 200 items per request)

```http
POST
/v2/returns/rejection
```