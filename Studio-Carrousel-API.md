# Stuio Carrousel API
## Add new image to Carrousel

Only Studio user can Add images to Carrousel.
For add an Image to Carrousel you have to send a POST request to:

```
    /carrousel
```
Where you have to send the [Header X-Authorization](https://github.com/amorenoh90/latatuadora/wiki/Authentication-Token) and the followig values:

- ```image```, File --- Image to be added

An example of the response will be:
```

{
    "studio": 1,
    "createdAt": "2017-07-13T00:54:53.473Z",
    "updatedAt": "2017-07-13T00:54:53.473Z",
    "id": 1
}
```
# Remove Image
Only Studio user can Remove images to Carrousel.
For remove an Image you have to send a DELETE request to:

```
    /carrousel/:id
```
Where ```id``` is the unique id of the image you want to delete and you have to send the [Header X-Authorization](https://github.com/amorenoh90/latatuadora/wiki/Authentication-Token)