# Tattoo API

## Create new Tatto
_Only Studio and Freelancer can Create new Tattoos_ <br>
To create a new Tattoo you have to send a POST request to:
```
/tattoo
```
where you have to send the  [Header X-Authorization](https://github.com/amorenoh90/latatuadora/wiki/Authentication-Token) and the followin values:

- ```element```: Integer   --- Element ID,
- ```style```: Integer     --- Style ID,
- ```partbody```: Integer  --- PartBody ID, 
- ```dimensionsX```: Float --- Tattoo dimensions X (cm),
- ```dimensionsY```: Float --- Tattoo dimensions Y (cm),
- ```name```: String       --- Tattoo Name,
- ```artist```: Integer  --- Tattoo Artist ID,
- ```image```: File        --- Tattoo Image 

## Aprove Tattoos
_Only Admin User can approve Tattoos_
To approve a Tattoo you have to send a PUT request to:
```
/tattoo/approve
```
where you have to send the [Header X-Authorization](https://github.com/amorenoh90/latatuadora/wiki/Authentication-Token) and the following values:
```js
{
  publicate: true
}
```

## Get Tattos
### Approved Tattoos
To get  **all Approved Tattoos** you have to send a GET request to:
 
```
    /tattoo
```
The response will be an Array, an example of response is:

```
[
  {
    "element": {
      "id": 8,
      "name": "Lobo",
      "createdAt": null,
      "updatedAt": null
    },
    "partbody": {
      "name": "Pies",
      "id": 7,
      "createdAt": null,
      "updatedAt": null
    },
    "style": {
      "name": "Trash Polka",
      "calculatorText": "styletext",
      "quotation": true,
      "imgUrl": null,
      "id": 5,
      "createdAt": null,
      "updatedAt": null
    },
    "id": 1,
    "dimensionsX": 1,
    "dimensionsY": 9,
    "image": "../images/mocktattoo.jpg",
    "name": "Tattoo",
    "publicate": true,
    "votes": 15,
    "createdAt": null,
    "updatedAt": null
  },
  {
    "element": {
      "id": 6,
      "name": "Arbol",
      "createdAt": null,
      "updatedAt": null
    },
    "partbody": {
      "name": "Manos",
      "id": 4,
      "createdAt": null,
      "updatedAt": null
    },
    "style": {
      "name": "OldSchol",
      "calculatorText": "styletext",
      "quotation": true,
      "imgUrl": null,
      "id": 1,
      "createdAt": null,
      "updatedAt": null
    },
    "id": 2,
    "dimensionsX": 4,
    "dimensionsY": 9,
    "image": "../images/mocktattoo.jpg",
    "name": "Tattoo",
    "publicate": true,
    "votes": 14,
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

```
[
  {
    "element": {
      "id": 8,
      "name": "Lobo",
      "createdAt": null,
      "updatedAt": null
    },
    "partbody": {
      "name": "Pies",
      "id": 7,
      "createdAt": null,
      "updatedAt": null
    },
    "style": {
      "name": "Trash Polka",
      "calculatorText": "styletext",
      "quotation": true,
      "imgUrl": null,
      "id": 5,
      "createdAt": null,
      "updatedAt": null
    },
    "id": 1,
    "dimensionsX": 1,
    "dimensionsY": 9,
    "image": "../images/mocktattoo.jpg",
    "name": "Tattoo",
    "publicate": false,
    "votes": 15,
    "createdAt": null,
    "updatedAt": null
  },
  {
    "element": {
      "id": 6,
      "name": "Arbol",
      "createdAt": null,
      "updatedAt": null
    },
    "partbody": {
      "name": "Manos",
      "id": 4,
      "createdAt": null,
      "updatedAt": null
    },
    "style": {
      "name": "OldSchol",
      "calculatorText": "styletext",
      "quotation": true,
      "imgUrl": null,
      "id": 1,
      "createdAt": null,
      "updatedAt": null
    },
    "id": 2,
    "dimensionsX": 4,
    "dimensionsY": 9,
    "image": "../images/mocktattoo.jpg",
    "name": "Tattoo",
    "publicate": false,
    "votes": 14,
    "createdAt": null,
    "updatedAt": null
  }
]
```

## Get Tattoo Filters

If you want to filter your request you have 3 filters: By style, by element, by bodypart and you can combine filters.

To apply filters to send a GET request to  ``` /tattoo``` whith a query string with following parameters:

- ```style``` : Integer
- ```element``` : Integer
- ```bodypart``` : Integer


Where style is the id of the style you want to filter, element is the id of the element you want to filter and bodypart is the id of the bodypart you want to filter.

 ### Sintax Example

 ```
 /tattoo?style=2&element=8&bodypart=11
 ``` 


## Pagination and Limit

If you want to limit the number of elements you will receive you have to send a query string with ```skip``` paramater 

 ### Sintax Example

 ```
 /tattoo?skpi=<integer>
 ``` 
 Default limit is 6.
 
 If you want to paginate your request you have to send a query string with the following parameters:

- ```skip``` : Integer, **required**
- ```page``` : Integer, **required**

 Where skip is the number of items you will receive per page, and page is the numer of page that you request.

 ### Sintax Example

 ```
 /tattoo?skip=2&page=2
 ```

## Favorites

### Add new Favorite Tattoo
To add a new favorite you have to send a POST request to:
 
```
    /tattoofav
```
where you have to send the [Header X-Autorization](https://github.com/amorenoh90/latatuadora/wiki/Authentication-Token) and values ​​that are specified below:

```tattooId: <integer> ``` **required**

The response will be:

```
{"message": "favorite is added"}
```

### Get Favorites Tattoos by User
To get a favorites Tattoos by User you have to send a Get request to:
 
```
    /tattoofav
```
where you have to send the [Header X-Autorization](https://github.com/amorenoh90/latatuadora/wiki/Authentication-Token)

The response will be an array like this:

```
[
    {
        "tattooId": {
            "id": 1,
            "dimensionsX": 3,
            "dimensionsY": 4,
            "image": url/image.jpg,
            "name": "tattoooooo",
            "publicate": false,
            "votes": null,
            "createdAt": "2017-06-16T20:25:55.000Z",
            "updatedAt": "2017-06-16T20:25:55.000Z",
            "element": 1,
            "partbody": 2,
            "style": 4,
            "artistId": 2,
            "freelancerId": null
        },
        "userId": 1,
        "id": 1,
        "createdAt": "2017-06-16T20:26:40.000Z",
        "updatedAt": "2017-06-16T20:26:40.000Z"
    },
{
        "tattooId": {
            "id": 2,
            "dimensionsX": 3,
            "dimensionsY": 4,
            "image": url/image.jpg,
            "name": "tattoooooo",
            "publicate": false,
            "votes": null,
            "createdAt": "2017-06-16T20:25:55.000Z",
            "updatedAt": "2017-06-16T20:25:55.000Z",
            "element": 1,
            "partbody": 2,
            "style": 4,
            "artist": 2,
            "freelancerId": null
        },
        "userId": 1,
        "id": 3,
        "createdAt": "2017-06-16T20:26:40.000Z",
        "updatedAt": "2017-06-16T20:26:40.000Z"
    }
]
```
### Remove Favorite Tattoo
To remove a favorite tattoo you have to send a DELETE request to:
 
```
    /tattoofav
```
where you have to send the [Header X-Autorization](https://github.com/amorenoh90/latatuadora/wiki/Authentication-Token) and values ​​that are specified below:

```tattooId: <integer> ``` **required**

The response will be:

```
{"message": "favorite is removed"}
```
## Approve Tattoo
For Approve tattoos you have to send a PUT request to:

```
/tattoo/approve/:id
```
Where ```id``` is the Tatto ID and you have to send the [Header X-Authorization](https://github.com/amorenoh90/latatuadora/wiki/Authentication-Token) and value ​​that are specified below:
  
- ```publicate```: Boolean  ---True for Approve Tatto 
