Get all the items filtered on return status

```http
GET
/v2/returns
```

There are two options to kobe with returns. You can either accept them or reject them and here´s how you do it:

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