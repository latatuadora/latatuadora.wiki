# Artist API
## Create Artist 
Only Studio users can Create new Artists. 
To create a new Artist you have to send a POST request to : 
```
    /artist
```
Where you have to send the [Header X-Authorization](https://github.com/amorenoh90/latatuadora/wiki/Authentication-Token) and values ​​that are specified below:

- ```name```: String --- Artist Name
- ```bio```: String --- 100 chars maximum

## Update Artist
Only Studio users can Update Artists.
To Update an Artist you have to send a PUT request to:
```
    /artist
```
Where you have to send the [Header X-Authorization](https://github.com/amorenoh90/latatuadora/wiki/Autentication-Token) and values ​​that are specified below:

- ```name```: String --- Artist Name,
- ```bio```: String --- 100 chars maximum
- ```avatar``` File --- Avatar of the artist

## Remove Artist
Only Studio users can Remove Artists.
To Update an Artist you have to send a DELETE request to:
```
    /artist/:id
```
Where ```id``` is the unique id of the artist you want to delete and you have to send the [Header X-Authorization](https://github.com/amorenoh90/latatuadora/wiki/Authentication-Token)

## GETs
For Get **all Artist** you have to send a GET request to: 
 ```
    /artist
```
#### TO DO 
Get by Studio