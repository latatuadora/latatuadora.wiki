# Login API

Through the Login API you may log a User or Studio or Freelancer by sending a POST request to 

`<apiurl>/login`

where you have to send the values ​​that are specified below:

- ```email``` : String, **required**
- ```password``` : String, **required**

The response will be a [Authentication Token](https://github.com/amorenoh90/latatuadora/wiki/Authentication-Token) and an indentifier usertype for example:

`{
   "token": <token>,
   "usertype": <Integer>  
}`

where `usertype` is the identifier of the type of user, based on userType constants:


```js
userType:{
        admin: 1,
        user: 2,
        studio: 3,
        freelance: 4,
        quotient: 5
    }
```