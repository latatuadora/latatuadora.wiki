# Logup API

Through the logup API you may registrer a new User or Studio or Freelancer by sending a POST request to 

`/logup`

where you have to send the values ​​that are specified below:

- ```form``` : String, **required**, <user, studio, freelancer>
- ```name``` : String, **required**
- ```telephone``` : integer, <min length: 8, max length: 10>
- ```email``` : String, **required**
- ```password``` : String, **required**
- ```certCofepris``` : Boolean
- ```profileImgUrl``` : File
- ```about``` : String
- ```shedule```: Array
- ```styles```: Array
- ```town```: String
- ```suburb```: String
- ```state```: String
- ```zones```: Array
- ```about```: String



Shedule array have contain:

- ```dayId``` : integer, **required**
- ```start```: integer, **required**
- ```end ```: integer, **required**

Styles array have contain:

- ```styleId``` : integer, **required**

Zones Array have contain:
- ```name```: String, **required**

The response will be a [Authentication Token](https://github.com/amorenoh90/latatuadora/wiki/Authentication-Token) for example:

`{"token": <token>}`



An example to register a new Studio:
```js
{
	"shedule":[{"dayId": 1, "start": 8, "end": 15 }, {"dayId": 2, "start": 8, "end": 15 }, {"dayId": 3, "start": 8, "end": 15 }],
	"styles": [{"styleId": 1}, {"styleId": 2}],
	"form": "studio",
	"name": "Studio-Test",
	"email": "userr@latatuadora.com",
	"password": "password",
	"state": "CDMX",
	"suburb": "Roma",
	"town": "Cuahutemoc",
	"street": "Chapultepec",
	"zc": "07000"
}
```
An example to register a new Freelancer
```js
{
	"form": "freelancer",
	"name": "Studio-Test",
	"email": "stusdio@latatuadora.com",
	"password": "password",
	"telephone": "55555555",
	"about": "Hola soy un Freelancer",
	"zones": [{"name": "centro"}, {"name": "Roma"}]
}
```
An example to register a new User
```js
{
	"form": "user",
	"name": "Studio-Test",
	"email": "stusdio@latatuadora.com",
	"password": "password"
}
```