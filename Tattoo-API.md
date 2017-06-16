# Tattoo API

## Favorites

### Add new Favorite Tattoo
To add a new favorite you have to send a POST request to:
 
```
    /tattoofav
```
where you have to send the header Autorization and values ​​that are specified below:

```tattooId: <integer> ``` **required**

The response will be:

```
{"message": "favorite is added"}
```


