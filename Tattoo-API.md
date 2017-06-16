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
[{
        "tattooId": 1,
        "userId": 1,
        "id": 2,
        "createdAt": "2017-06-16T19:57:13.000Z",
        "updatedAt": "2017-06-16T19:57:13.000Z"
},
{
        "tattooId": 2,
        "userId": 1,
        "id": 2,
        "createdAt": "2017-06-16T19:57:13.000Z",
        "updatedAt": "2017-06-16T19:57:13.000Z"
}]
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