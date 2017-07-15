# Quotation API

Through the quotation API you may obtain a tattoo quote by sending a POST request to 

`/quotation`

where you have to send the values ​​that are specified below:

- ```dimensionsX```: float, **required**
- ```dimensionsY```: float, **required**
- ```style```: integer, **required**
- ```comments```: String 
- ```name``` : String, **required**
- ```telephone``` : integer, <min length: 8, max length: 10>
- ```email``` : String, **required**
- ```city``` : String
- ```reference``` : File
- ```studioId``` : integer



If you send a studioId the response will be:

`{"messsage": "Are you quoting with study"}`

If you don't send a studioId the answer will be minAmount and maxAmount values for example:

`{"minAmount": "300", "maxAmount": "500", "styletext":  "styetext"}`


To update the status of the quote you have to send PUT request to

`/quotation`

Where you have to send the following value:

- ```used```: boolean, **required**


The default value is False.