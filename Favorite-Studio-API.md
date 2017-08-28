## Add new Favorite Studio
To add a new favorite you have to send a POST request to:
 
```
    /studiofav
```
where you have to send the [Header X-Authorization](https://github.com/amorenoh90/latatuadora/wiki/Authentication-Token) and values ​​that are specified below:

- ```studio: Integer ``` **required**  --- Favorite Studio ID

The response will be:

```js
{"message": "favorite is added"}
```

### Get Favorites Studio by User
To get a favorites Studio by User you have to send a Get request to:
 
```
    /studiofav
```
where you have to send the [Header X-Authorization](https://github.com/amorenoh90/latatuadora/wiki/Authentication-Token)

The response will be an array like this:

```js
[ { studio: 
     { name: 'studiotest1',
       certCofepris: false,
       membership: 1,
       createdAt: '2017-07-19T00:25:10.373Z',
       updatedAt: '2017-07-19T00:25:10.373Z',
       id: 1 },
    user: 1,
    createdAt: '2017-07-19T00:25:10.408Z',
    updatedAt: '2017-07-19T00:25:10.408Z',
    id: 1 },
  { studio: 
     { name: 'studiotest2',
       certCofepris: false,
       membership: 1,
       createdAt: '2017-07-19T00:25:10.380Z',
       updatedAt: '2017-07-19T00:25:10.380Z',
       id: 2 },
    user: 1,
    createdAt: '2017-07-19T00:25:10.428Z',
    updatedAt: '2017-07-19T00:25:10.428Z',
    id: 2 }
 ]

```

### Get all favorites of a studio
To get a favorites Studio by User you have to send a Get request to:
 
```
    /studiofav/count
```
No token required.

```
{ count: 0 }
```


### Remove Favorite Studio
To remove a favorite flash you have to send a DELETE request to:
 
```
    /studiofav
```
where you have to send the [Header X-Authorization](https://github.com/amorenoh90/latatuadora/wiki/Authentication-Token) and values ​​that are specified below:

- ```studio: Integer ``` **required**  ---Favorite Studio ID

The response will be:

```js
{"message": "favorite is removed"}
```