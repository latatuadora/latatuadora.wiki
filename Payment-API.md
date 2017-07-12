# Payment API

Through the api of payment you can request charges for purchases of flashes <or memberships> according to the method of payment that the client chooses. There are 3 payment methods,Conekta, PayPal and Compropago which are described below your use of each one.

## Conekta

With conekta you can apply for credit or debit card charges. 

To request a charge through Conekta you have to send a POST request to '/conekta' where you have to send the  [Header X-Authorization](https://github.com/amorenoh90/latatuadora/wiki/Autentication-Token) and values ​​that are specified below:


If the buyer has already registered a card, only the following fields are required:
- itemId: <integer>, **required**     --- Id of the item to be purchased,
- itemType: <integer>,  **required**  --- Id of the type of item to be purchased (flash, leads, membership)

If the buyer uses a new card the following fields will be required (in addition to the previous ones):
- cardname: String, **required**      --- Name in the card,
- conektaTokenId: String, **required**  --- Token that generates the Conekta API


*To generate the token in the frontend it is necessary to implement the API of conekta*



## PayPal

send to: '/paypal' to request a charge where you have to send the values ​​that are specified below:

If the buyer uses a new card the following fields will be required, in addition to the previous ones
{
- itemId: <integer>, **required**     --- Id of the item to be purchased,
- itemType: <integer>,  **required**  --- Id of the type of item to be purchased (flash, leads, membership),
}

If payment was authorized the request will be
{

}

If payment was canceled
{
	{"message": "payment canceled"}
}
## ComproPago

send to: '/compropago' to request a charge where you have to send the values ​​that are specified below:


 - itemId: <integer>, *required*     --- Id of the item to be purchased,
 - itemType: <integer>,  *required*  --- Id of the type of item to be purchased,
 - payment_type <string>, *required* --- Place where the user requests to pay

The response will be
{
  status: <string> --- Payment status,
  instruction: <array> --- Instructions for payment,
  item: <string>      --- Item purchased
}