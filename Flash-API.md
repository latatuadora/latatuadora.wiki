# Flash API
## Create new Tatto
_Only Studio and Freelancer can Create new Tattoos_ <br>
To create a new Tattoo you have to send a POST request to:
```
/flash
```
where you have to send the  [Header X-Authorization](https://github.com/amorenoh90/latatuadora/wiki/Authentication-Token) and the followin values:

- ```amount```: Float        --- Flash Price,
- ```sizeId```: Integer      --- Size ID,
- ```significant```: String  --- PartBody ID, 
- ```artistId```: Integer    --- Artist ID,
- ```styleId```: Array       --- Array Style IDs,
- ```elementId```: Array     --- Array Element IDs,
- ```artist```: Integer    --- Tattoo Artist ID,
- ```realImage```: File      --- Real Tattoo Image, 
- ```sellImage```: File      --- Sell Tattoo Image

**styleId** Array have contain:
- style, Integer ---Style ID

**elementId** Array have contain:
- element, Integer ---Element ID

An example of request:
```js
{
	"amount":150,
	"sizeId":2,
	"significant": "Mock New Flash",
	"artistId":1,
	"style": [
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
    "amount": 150,
    "sizeId": 2,
    "significant": "Mock New Flash",
    "artist": 1,
    "copyrigth": true,
    "sell": false,
    "createdAt": "2017-07-14T21:32:58.000Z",
    "updatedAt": "2017-07-14T21:32:58.000Z",
    "id": 18,
    "realImageUrl": null,
    "sellImageUrl": null,
    "publicate": "false"
}
``` 
## Approve Flash
_Only Admin User can approve Flash_ 


For Approve flashes you have to send a PUT request to:

```
/flash/approve/:id
```
Where ```id``` is the Flash ID and you have to send the [Header X-Authorization](https://github.com/amorenoh90/latatuadora/wiki/Authentication-Token) and value ​​that are specified below:
  
- ```publicate```: Boolean  ---True for Approve Flash

## Get Flash
### Get Approved Flashes
To get  **all approved Flash** you have to send a GET request to:
 
```
    /flash
```
The response will be an Array, an example of response is:

```js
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
    "publicated": true,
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
    "publicated": true,
    "createdAt": null,
    "updatedAt": null
  }
]
```
### Get Not approved Tattoos
_Only Admin User can consult not approved Tattoos_

To get  **all not Approved Tattoos** you have to send a GET request to:
 
```
    /tattoo/notApproved
```
Where you have to send the [Header X-Authorization](https://github.com/amorenoh90/latatuadora/wiki/Authentication-Token)
The response will be an Array, an example of response is:
```js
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
    "publicated": false,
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
    "publicated": false,
    "createdAt": null,
    "updatedAt": null
  }
]
```
## Get flashes by Studio
To get  flashes by studio you have to send a GET request to:
 
```
    /tattoo/studio/:id
```
Where ```id``` is the Studio ID.
The response will be an Array, an example of response is:
```js
[   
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
    "publicated": false,
    "createdAt": null,
    "updatedAt": null,
    "studio": 1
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
where you have to send the [Header X-Authorization](https://github.com/amorenoh90/latatuadora/wiki/Authentication-Token) and values ​​that are specified below:

- ```flashId: <integer> ``` **required**

The response will be:

```js
{"message": "favorite is added"}
```

### Get Favorites Flashs by User
To get a favorites Flashs by User you have to send a Get request to:
 
```
    /flashfav
```
where you have to send the [Header X-Authorization](https://github.com/amorenoh90/latatuadora/wiki/Authentication-Token)

The response will be an array like this:

```js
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
where you have to send the [Header X-Authorization](https://github.com/amorenoh90/latatuadora/wiki/Authentication-Token) and values ​​that are specified below:

- ```flashId: <integer> ``` **required**

The response will be:

```js
{"message": "favorite is removed"}
```

### Removing a Flash
To remove a flash you must to send a `DELETE` request to: `/flash` specifying the flash id as follows:

```JSON
{
   "flash": "id"
}
```

### Publishing a Flash
To publish a flash you must to send a `POST` request to: `/flash/publish` specifying the flash id as follows:

```JSON
{
   "flash": "id"
}
```
### Updating a Flash
To update a flash you must to send a `PUT` request to: `/flash` specifying the flash id and parameters to be modified, as follows:

```JSON
{
  "amount":900,
  "sizeId":2,
  "significant":"modified flash",
  "artist":2,
  "copyrigth":false,
  "styleId":7,
  "elementId":4,
  "publicate":false,
  "id":1
}
```

### Getting sold Flashes
To get an array of sold flashes you must to send a `GET` request to: `/flash/sold`.
