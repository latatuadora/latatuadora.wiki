# Flash API## Get Flash
To get  **all Flash** you have to send a GET request to:
 
```
    /flash
```
The response will be an Array, an example of response is:

```
```

## Get flash Filters

If you want to filter your request you have 3 filters: By style, by element and you can combine filters.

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
where you have to send the [Header Autorization](https://github.com/amorenoh90/latatuadora/wiki/Autentication-Token) and values ​​that are specified below:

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
where you have to send the [Header Autorization](https://github.com/amorenoh90/latatuadora/wiki/Autentication-Token)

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
where you have to send the [Header Autorization](https://github.com/amorenoh90/latatuadora/wiki/Autentication-Token) and values ​​that are specified below:

```flashId: <integer> ``` **required**

The response will be:

```
{"message": "favorite is removed"}
```