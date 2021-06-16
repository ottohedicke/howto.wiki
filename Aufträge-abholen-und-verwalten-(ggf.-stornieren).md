**Statusübergänge in den Aufträgen**

A position item can be in different fulfillment states (attribute 'fulfillmentStatus'):

`ANNOUNCED` A position item which was ordered via payment method Prepayment. Such an item can be reserved for the customer in logistics but must not be shipped yet.  
`PROCESSABLE` This position item is ready to be processed.  
`SENT` The item was shipped. These items were processed by the Shipments interface.  
`RETURNED` The item was returned. These items were processed by the Returns interface.  
`CANCELLED_BY_PARTNER` This position item was cancelled and won't be processed any further.  
`CANCELLED_BY_MARKETPLACE` This position item was cancelled by the market place and won't be processed any further.  

The position item states determine the whole order's lifecycle state:

The order will be classified as ANNOUNCED, PROCESSABLE, SENT, or RETURNED if at least one position item is in an analogous state AND all other position items have the same or higher state according to above-mentioned list.
The order will also be classified as CANCELLED_BY_MARKETPLACE or CANCELLED_BY_PARTNER if it has at least one position item in fulfillment state CANCELLED_BY_MARKETPLACE resp. CANCELLED_BY_PARTNER.
The latest lifecycle change is recorded in order attribute 'lifecycleChangeDate'.

**Wie erhalte ich die für mich abzuwickelnden Aufträge?**

Alle Aufträge ohne Filter abrufen: `https://api.otto.market/v4/orders`  
Aufträge nach fullFillmentStatus `PROCESSABLE` gefiltert abrufen: `https://api.otto.market/v4/orders?fulfillmentStatus=PROCESSABLE`

&fulfillmentStatus=CANCELLED_BY_MARKETPLACE

Mehr dazu in unserer API-Dokumentation: https://api.otto.market/docs/05_Orders/v4/order-interface.html#/All/findPartnerOrders