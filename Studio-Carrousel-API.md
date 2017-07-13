# Stuio Carrousel API
## Add new image to Carrousel

Only Studio user can Add images to Carrousel.
For add an Image to Carrousel you have to send a POST request to:

```
    /carrousell
```
where you have to send the [Header X-Authorization](https://github.com/amorenoh90/latatuadora/wiki/Autentication-Token) and the followig values:

- image, File --- Image to be added

An example of the response will be:
```

{
    "studio": 1,
    "createdAt": "2017-07-13T00:54:53.473Z",
    "updatedAt": "2017-07-13T00:54:53.473Z",
    "id": 1
}
```