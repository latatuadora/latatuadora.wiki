# Payment API

Through the api of payment you can request charges for purchases of flashes <or memberships> according to the method of payment that the client chooses. There are 3 payment methods, [Conekta](https://github.com/amorenoh90/latatuadora/wiki/Payment-API#conekta), [PayPal](https://github.com/amorenoh90/latatuadora/wiki/Payment-API#paypal) and [Compropago](https://github.com/amorenoh90/latatuadora/wiki/Payment-API#compropago) which are described below your use of each one.

## Conekta

With conekta you can apply for credit or debit card charges. 

To request a charge through Conekta you have to send a POST request to '/conekta' where you have to send the  [Header X-Authorization](https://github.com/amorenoh90/latatuadora/wiki/Autentication-Token) and values ​​that are specified below:


- ```itemId```: Integer, **required**     --- Id of the item to be purchased,
- ```itemType```: Integer,  *required*  --- Id of the type of item to be purchased based on the 
[itemType constants](https://github.com/amorenoh90/latatuadora/wiki/Payment-API#itemtype-constants),
- ```cardname```: String, **required**      --- Name in the card,
- ```conektaTokenId```: String, **required**  --- Token that generates the Conekta API


_*If you are going to buy a flash the itemType is required_


*To generate the token in the frontend it is necessary to implement the API of conekta*

Example of implementation of Conekta on the Frontend: [Conekta Front Example](https://github.com/amorenoh90/latatuadora/blob/core/22_purchases_edwin/views/pagoconekta.ejs)

## PayPal

send to: '/paypal' to request a charge where you have to send the values ​​that are specified below:

- ```itemId```: Integer, *     --- Id of the item to be purchased,
- ```itemType```: Integer,  **required**  --- Id of the type of item to be purchased based on the 
[itemType constants](https://github.com/amorenoh90/latatuadora/wiki/Payment-API#itemtype-constants),

_*If you are going to buy a flash the itemType is required_

If payment was authorized the request example will be:
- For Flash
```js
{
  "message": "Paid",
  "amount": {
    "total": "300.00",
    "currency": "MXN",
    "details": {}
  },
  "items": [
    {
      "name": "flash-2",
      "sku": "2",
      "description": "mylife",
      "price": "300.00",
      "currency": "MXN",
      "quantity": 1
    }
  ]
}
```
- For Memberships
```js
{
  "purchaseId": "EC-6E658664266899935",
  "reference": 1,
  "id": 3,
  "createdAt": "2017-07-13T23:23:23.000Z",
  "updatedAt": "2017-07-13T23:24:02.000Z",
  "user": 19,
  "status": 2,
  "itemType": 2
}
```
If payment was canceled
```js
{
    {"message": "payment canceled"}
}
```
## ComproPago
### ComproPago Options


To request a charge with compropago you need to know the places where you can pay according to the price of the product to be bought. To get those places you have to send a GET request to ``` /compropagooptions``` whith a query string with following parameters: 
### Request Charges
send to: '/compropago' to request a charge where you have to send the values ​​that are specified below:


 - ```itemId```: Integer, **required**     --- Id of the item to be purchased,
 - ```itemType```: Integer,  **required**  --- Id of the type of item to be purchased based on the 
[itemType constants](https://github.com/amorenoh90/latatuadora/wiki/Payment-API#itemtype-constants),
 - ```payment_type``` : String, **required** --- Place where the user requests to pay, based on the `internal_name` of [ComproPago Options](https://github.com/amorenoh90/latatuadora/wiki/Payment-API#compropago-options)

The response will be:

```js
{
  status: <string> --- Payment status,
  instruction: <array> --- Instructions for payment,
  item: <string>      --- Item purchased
}
- ```price``` : Float
```

Where price is the amount of the item you want to pay.

 ### Sintax Example

 ```
 /compropagooptions?price=300
 ``` 
The response will be:

```
{
    "points": "[
{\"in### itemType Constantsternal_name\":\"SEVEN_ELEVEN\",\"availability\":\"08:00 hrs - 20:00 hrs\",\"name\":\"7Eleven\",\"rank\":1,\"transaction_limit\":18000,\"commission\":8,\"is_active\":true,\"store_image\":\"seven.png\",\"image_small\":\"https://s3.amazonaws.com/compropago/assets/images/receipt/label-SEVEN_ELEVEN.png\",\"image_medium\":\"https://s3.amazonaws.com/compropago/assets/images/receipt/receipt-seven-medium.png\",\"image_large\":null},{\"internal_name\":\"OXXO\",\"availability\":\"08:00 hrs - 20:00 hrs\",\"name\":\"Oxxo\",\"rank\":2,\"transaction_limit\":19000,\"commission\":9,\"is_active\":true,\"store_image\":\"oxxo.png\",\"image_small\":\"https://s3.amazonaws.com/compropago/assets/images/receipt/label-OXXO.png\",\"image_medium\":\"https://s3.amazonaws.com/compropago/assets/images/receipt/receipt-oxxo-medium.png\",\"image_large\":null}]"
}
```
### Request Charges
send to: '/compropago' to request a charge where you have to send the values ​​that are specified below:


 - ```itemId```: Integer, **required**     --- Id of the item to be purchased,
 - ```itemType```: Integer,  **required**  --- Id of the type of item to be purchased based on the 
[itemType constants](https://github.com/amorenoh90/latatuadora/wiki/Payment-API#itemtype-constants),
 - ```payment_type```: String>, **required** --- Place where the user requests to pay, based on the `internal_name` of [ComproPago Options](https://github.com/amorenoh90/latatuadora/wiki/Payment-API#compropago-options)

The response will be:

```
{
  ```status```: String --- Payment status,
  ```instruction```: Array --- Instructions for payment,
  ```item```: String      --- Item purchased
}
```

# itemType Constants

- 1: "Flash",
- 2: "StudioMembership", 
- 3: "FreelanceMembership",
- 4: "Leads"