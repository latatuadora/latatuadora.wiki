## Add new Favorite Studio/Freelancer
To add a new favorite you have to send a POST request to:
 
```
    /studiofav
```
OR
```
    /freelancerfav
```
where you have to send the [Header X-Authorization](https://github.com/amorenoh90/latatuadora/wiki/Authentication-Token) and values ​​that are specified below:

- ```studio: Integer ``` **required**  --- Favorite Studio ID
OR
- ```freelancer: Integer ``` **required**  --- Favorite freelancer ID

The response will be:

```js
{"message": "favorite is added"}
```

### Get Favorites Studio/Freelancer by User
To get a favorites Studio/Freelancer by User you have to send a Get request to:
 
```
    /studiofav
```
OR
```
    /freelancerfav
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

### Get all favorites of a studio/freelancer
To get the count of favorites of a studio/freelancer, you have to send a Get request to:
 
```
    /studiofav/count
```
OR
```
    /freelancerfav/count
```
No token required.

```
{ count: 0 }
```


### Remove Favorite Studio/Freelancer
To remove a favorite Studio/Freelancer you have to send a DELETE request to:
 
```
    /studiofav
```

OR

```
    /freelancerfav
```
where you have to send the [Header X-Authorization](https://github.com/amorenoh90/latatuadora/wiki/Authentication-Token) and values ​​that are specified below:

- ```studio: Integer ``` **required**  ---Favorite Studio ID

OR

- ```freelancer: Integer ``` **required**  ---Favorite freelancer ID

The response will be:

```js
{"message": "favorite is removed"}
```