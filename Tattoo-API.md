# Tattoo API

## Favorites

### Add new Favorite Tattoo
To add a new favorite you have to send a POST request to:
 
```
    /tattoofav
```
where you have to send the [Header Autorization](https://github.com/amorenoh90/latatuadora/wiki/Autentication-Token) and values ​​that are specified below:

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
where you have to send the [Header Autorization](https://github.com/amorenoh90/latatuadora/wiki/Autentication-Token)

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
            "artistId": 2,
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
where you have to send the [Header Autorization](https://github.com/amorenoh90/latatuadora/wiki/Autentication-Token) and values ​​that are specified below:

```tattooId: <integer> ``` **required**

The response will be:

```
{"message": "favorite is removed"}
```