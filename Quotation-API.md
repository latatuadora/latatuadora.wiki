# Quotation API

Through the quotation API you may obtain a tattoo quote by sending a POST request to 

`/quotation`

>If you send the [Header X-Authorization](https://github.com/amorenoh90/latatuadora/wiki/Authentication-Token) the quote will be linked to the user that contains the token.

where you have to send the values ​​that are specified below:

- ```dimensionsX```: float, **required**
- ```dimensionsY```: float, **required**
- ```bodypart```: integer, **required**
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


## Find Quotations by Studio

To search for quotes by study you have to send a GET reques to
```
/quotation/studio
```
Where you have to send the  [Header X-Authorization](https://github.com/amorenoh90/latatuadora/wiki/Authentication-Token)


A response example would be: 
```js
[
    {
        "styleId": 5,
        "userId": 2,
        "bodypartId": 5,
        "studioId": 1,
        "dimensionsX": 10,
        "dimensionsY": 9,
        "comments": "mock",
        "used": false,
        "id": 1,
        "createdAt": "2017-07-17T20:45:33.000Z",
        "updatedAt": "2017-07-17T20:45:33.000Z"
    }
]
```