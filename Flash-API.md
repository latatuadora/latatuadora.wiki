# Flash API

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
        "id": 1,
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