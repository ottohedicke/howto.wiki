# Best practice test cases

Purpose

We´ve sorted basic functions by endpoint. You should be able to solve the test cases depending on which endpoint you´re using in the api.

1. Products
2. Quantities
3. Orders
4. Shipments
5. Returns

## Products

Goal: We want to test the successful and incorrect creation of several products as well as the deactivation of the 
products. The successful display of the errors and OTTO categories should also be tested. 

### Test case #1

Download the valid category list using the appropriate endpoint and load it into your mapping interface.  
**Bonus tip:** By fetching the fields feature and featureRelevance you´ll have a better overview of the attribute relevance.

### Test case #2

Download the valid brand list over the appropriate endpoint and load it into your system. Please send us a screenshot of the brand selection 
option in your system. 

### Test case #3

Please send us a product with the brand=wrong, the category=wrong and an attribute with the name=wrong and the 
value=wrong and send us a screenshot of the error display in your system. 
Please deactivate a SKU from the product created in test case 1 and send us a screenshot of the deactivation display in your 
system.

### Test case #4

Please send us a product with the brand=wrong, the category=wrong and an attribute with the name=wrong and the 
value=wrong and send us a screenshot of the error display in your system. 

### Test case #5

Please deactivate a SKU from the product created in test case 1 and send us a screenshot of the deactivation display in your 
system. 

## Quantities

Goal: We want to test the successful transfer of inventory to existing SKUs.

### Test case #6

Please send a positive inventory via the interface for three of the successfully submitted SKUs. 
Question: How often do you typically transfer inventory updates?

## Orders

Goal: We want to test the processes for pulling orders in different statuses using self-generated test orders. The 
cancellation process is also to be tested.

### Test case #7

Generate the collection of 16 test orders (in 8 scenarios) via the order generator and pull the orders in the status "PROCESSABLE" and send us a 
screenshot of the representation of the orders in your system. 

### Test case #8

GET the orders in the status "ANNOUNCED" and send us a screenshot of the representation of the blocked orders in your system.

### Test case #9

GET the orders in the status "ANNOUNCED" and send us a screenshot of the representation of the blocked orders in your system.

### Test case #10

Use one of the orders from scenario 7 and simply cancel an item from the order using the appropriate interface.

## Shipments

Goal: We want to test the shipping processes and consider the special feature of the returnTrackingKey for 
parcel shipping. Test cases for parcel shipping and forwarding shipping are to be executed. 

### Test case #11

Use one of the orders from scenario 1 and report the items in a shipment as shipped.

### Test case #12

Use one of the orders from scenario 1 and report the items in a shipment as shipped.

### Test case #13

Use one of the orders from scenario 3 and report the item as shipped in a shipment. 

### Test case #14

Use one of the orders from scenario 3 and report the item as shipped in a shipment. 

## Returns

Goal: Finally, the return case should be checked and a return accepted and rejected for an item successfully 
marked as shipped. 

### Test case #15

Use one of the orders from scenario 3 and report the item as shipped in a shipment. 

### Test case #16

Use the order marked as shipped from test case 12 and report the item as an unaccepted return (rejection)

