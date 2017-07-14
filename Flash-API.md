# Flash API
## Create new Tatto
_Only Studio and Freelancer can Create new Tattoos_ <br>
To create a new Tattoo you have to send a POST request to:
```
/flash
```
where you have to send the  [Header X-Authorization](https://github.com/amorenoh90/latatuadora/wiki/Autentication-Token) and the followin values:

- amount: Float        --- Flash Price,
- sizeId: Integer      --- Size ID,
- significant: String  --- PartBody ID, 
- artistId: Integer    --- Artist ID,
- styleId: Array       --- Array Style IDs,
- elementId: Array     --- Array Element IDs,
- artistId: Integer    --- Tattoo Artist ID,
- realImage: File      --- Real Tattoo Image, 
- sellImage: File      --- Sell Tattoo Image

styleId Array have contain:
- style, Integer ---Style ID

elementId Array have contain:
- style, Integer ---Element ID
An example of request:
```js
{
	"amount":1,
	"sizeId":2,
	"significant":3,
	"artistId":1,
	"styleId": [
			{"style": 1},
			{"style": 5}
		],
	"elementId":[
		{"element": 7},
                {"element": 4}
	],
	"copyrigth":"true"
}
```
An example of response will be:
```js
{
  "elementId": [
    {
      "flashId": 17,
      "element": 10,
      "id": 13,
      "createdAt": "2017-07-14T21:27:10.000Z",
      "updatedAt": "2017-07-14T21:27:10.000Z"
    },
    {
      "flashId": 17,
      "element": 11,
      "id": 14,
      "createdAt": "2017-07-14T21:27:10.000Z",
      "updatedAt": "2017-07-14T21:27:10.000Z"
    }
  ],
  "styleId": [
    {
      "flashId": 17,
      "style": 12,
      "id": 9,
      "createdAt": "2017-07-14T21:27:10.000Z",
      "updatedAt": "2017-07-14T21:27:10.000Z"
    },
    {
      "flashId": 17,
      "style": 55,
      "id": 10,
      "createdAt": "2017-07-14T21:27:10.000Z",
      "updatedAt": "2017-07-14T21:27:10.000Z"
    }
  ],
  "realImageUrl": null,
  "sellImageUrl": null,
  "amount": 1,
  "significant": "3",
  "copyrigth": true,
  "sell": false,
  "id": 17,
  "createdAt": "2017-07-14T21:27:10.000Z",
  "updatedAt": "2017-07-14T21:27:10.000Z"
}
``` 

## Get Flash
To get  **all Flash** you have to send a GET request to:
 
```
    /flash
```
The response will be an Array, an example of response is:

```
[
  {
    "elementId": [
      {
        "flashId": 1,
        "element": 2,
        "id": 11,
        "createdAt": null,
        "updatedAt": null
      }
    ],
    "styleId": [
      {
        "flashId": 1,
        "style": 2,
        "id": 1,
        "createdAt": null,
        "updatedAt": null
      },
      {
        "flashId": 1,
        "style": 1,
        "id": 3,
        "createdAt": null,
        "updatedAt": null
      },
      {
        "flashId": 1,
        "style": 7,
        "id": 14,
        "createdAt": null,
        "updatedAt": null
      }
    ],
    "sizeId": {
      "description": "large",
      "id": 3,
      "createdAt": null,
      "updatedAt": null
    },
    "realImageUrl": "../images/realImg.jpg",
    "sellImageUrl": "../images/sellImg.jpg",
    "amount": 250,
    "significant": "mock signicant",
    "copyrigth": true,
    "sell": false,
    "id": 1,
    "createdAt": null,
    "updatedAt": null
  },
  {
    "elementId": [
      {
        "flashId": 2,
        "element": 8,
        "id": 7,
        "createdAt": null,
        "updatedAt": null
      },
      {
        "flashId": 2,
        "element": 1,
        "id": 14,
        "createdAt": null,
        "updatedAt": null
      }
    ],
    "styleId": [
      {
        "flashId": 2,
        "style": 9,
        "id": 13,
        "createdAt": null,
        "updatedAt": null
      },
      {
        "flashId": 2,
        "style": 4,
        "id": 18,
        "createdAt": null,
        "updatedAt": null
      }
    ],
    "sizeId": {
      "description": "medium",
      "id": 2,
      "createdAt": null,
      "updatedAt": null
    },
    "realImageUrl": "../images/realImg.jpg",
    "sellImageUrl": "../images/sellImg.jpg",
    "amount": 300,
    "significant": "mock signicant",
    "copyrigth": true,
    "sell": false,
    "id": 2,
    "createdAt": null,
    "updatedAt": null
  }
]
```

## Get flash Filters

If you want to filter your request you have 2 filters: By style and by element and you can combine filters.

To apply filters to send a GET request to  ``` /flash``` whith a query string with following parameters:

- ```style``` : Integer
- ```element``` : Integer


Where style is the id of the style you want to filter, element is the id of the element you want to filter.

 ### Sintax Example

 ```
 /flash?style=2&element=8
 ``` 


## Pagination and Limit

If you want to limit the number of elements you will receive you have to send a query string with ```skip``` paramater 

 ### Sintax Example

 ```
 /flash?skpi=<integer>
 ``` 
 Default limit is 6.
 
 If you want to paginate your request you have to send a query string with the following parameters:

- ```skip``` : Integer, **required**
- ```page``` : Integer, **required**

 Where skip is the number of items you will receive per page, and page is the numer of page that you request.

 ### Sintax Example

 ```
 /flash?skip=2&page=2
 ```

## Favorites

### Add new Favorite Flash
To add a new favorite you have to send a POST request to:
 
```
    /flashfav
```
where you have to send the [Header X-Authorization](https://github.com/amorenoh90/latatuadora/wiki/Autentication-Token) and values ​​that are specified below:

```flashId: <integer> ``` **required**

The response will be:

```
{"message": "favorite is added"}
```

### Get Favorites Flashs by User
To get a favorites Flashs by User you have to send a Get request to:
 
```
    /flashfav
```
where you have to send the [Header X-Authorization](https://github.com/amorenoh90/latatuadora/wiki/Autentication-Token)

The response will be an array like this:

```
[{
        "flashId": {
            "realImageUrl": url/imge.jpg,
            "sellImageUrl": url/imge.jpg,
            "amount": 300,
            "significant": "life",
            "copyrigth": true,
            "sell": false,
            "id": 1,
            "createdAt": "2017-06-16T20:13:06.000Z",
            "updatedAt": "2017-06-16T20:13:06.000Z",
            "sizeId": 1,
            "artistId": 1
        },
        "userId": 1,
        "id": 1,
        "createdAt": "2017-06-16T20:14:03.000Z",
        "updatedAt": "2017-06-16T20:14:03.000Z"
    },
{
        "flashId": {
            "realImageUrl": url/imge.jpg,
            "sellImageUrl": url/imge.jpg,
            "amount": 300,
            "significant": "life",
            "copyrigth": true,
            "sell": false,
            "id": 2,
            "createdAt": "2017-06-16T20:13:06.000Z",
            "updatedAt": "2017-06-16T20:13:06.000Z",
            "sizeId": 1,
            "artistId": 1
        },
        "userId": 1,
        "id": 2,
        "createdAt": "2017-06-16T20:14:03.000Z",
        "updatedAt": "2017-06-16T20:14:03.000Z"
    }]
```
### Remove Favorite Flash
To remove a favorite flash you have to send a DELETE request to:
 
```
    /flashfav
```
where you have to send the [Header X-Authorization](https://github.com/amorenoh90/latatuadora/wiki/Autentication-Token) and values ​​that are specified below:

```flashId: <integer> ``` **required**

The response will be:

```
{"message": "favorite is removed"}
```