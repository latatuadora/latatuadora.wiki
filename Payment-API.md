# Payment API

Through the api of payment you can request charges for purchases of flashes <or memberships> according to the method of payment that the client chooses. There are 3 payment methods,Conekta, PayPal and Compropago which are described below your use of each one.

## Conekta

With conekta you can apply for credit or debit card charges. 

To request a charge through Conekta you have to send a POST request to '/conekta' where you have to send the  [Header X-Authorization](https://github.com/amorenoh90/latatuadora/wiki/Autentication-Token) and values ​​that are specified below:


- itemId: <integer>, **required**     --- Id of the item to be purchased,
- itemType: <integer> *  --- Id of the type of item to be purchased (flash, leads, membership),
- cardname: String, **required**      --- Name in the card,
- conektaTokenId: String, **required**  --- Token that generates the Conekta API


_If you are going to buy a flash the itemType is required_


*To generate the token in the frontend it is necessary to implement the API of conekta*

Example of implementation of Conekta on the Frontend:

```html
<!DOCTYPE html>
<html>
<head>
	<title>Coneckta</title>
	<script type="text/javascript" src="https://ajax.googleapis.com/ajax/libs/jquery/1.10.2/jquery.min.js"></script>
	<script type="text/javascript" src="https://conektaapi.s3.amazonaws.com/v0.3.2/js/conekta.js"></script>
</head>
<body>
<form action="" method="POST" id="card-form">
  <span class="card-errors"></span>
  <div>
    <label>
      <span>Itemid</span>
      <input name="itemId" type="text" value="1">
    </label>
  </div>
  <div>
    <label>
      <span>itemType</span>
      <input  name="itemType" type="text" value="1">
    </label>
  </div>
  <div>
    <label>
      <span>Nombre del tarjetahabiente</span>
      <input type="text" size="20" name="cardname" data-conekta="card[name]" value='more'>
    </label>
  </div>
  <div>
    <label>
      <span>Número de tarjeta de crédito</span>
      <input type="text" size="20" data-conekta="card[number]" value="4111111111111111">
    </label>
  </div>
  <div>
    <label>
      <span>CVC</span>
      <input type="text" size="4" data-conekta="card[cvc]" value="123">
    </label>
  </div>
  <div>
    <label>
      <span>Fecha de expiración (MM/AAAA)</span>
      <input type="text" size="2" data-conekta="card[exp_month]" value="11">
    </label>
    <span>/</span>
    <input type="text" size="4" data-conekta="card[exp_year]" value="2020">
  </div>
  <button type="submit">Crear token</button>
</form>
</body>
<script type="text/javascript" >
  Conekta.setPublishableKey('key_M2HdEL2ahZwhK73am8D9n6g');

  var conektaSuccessResponseHandler = function(token) {
    var $form = $("#card-form");
    //Inserta el token_id en la forma para que se envíe al servidor
    $form.append($("<input type='hidden' name='conektaTokenId'>").val(token.id));
    $form.get(0).submit(); //Hace submit
  };
  var conektaErrorResponseHandler = function(response) {
    var $form = $("#card-form");
    $form.find(".card-errors").text(response.message_to_purchaser);
    $form.find("button").prop("disabled", false);
  };

  //jQuery para que genere el token después de dar click en submit
  $(function () {
    $("#card-form").submit(function(event) {
      var $form = $(this);
      // Previene hacer submit más de una vez
      $form.find("button").prop("disabled", true);
      Conekta.token.create($form, conektaSuccessResponseHandler, conektaErrorResponseHandler);
      return false;
    });
  });
</script>

</html>

```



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