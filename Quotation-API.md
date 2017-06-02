# Quotation API

Through the quotation API you may obtain a tattoo quote by sending a POST request to 

`/quotation`

where you have to send the values ​​that are specified below:

- ```dimensionsX```: float, **required**
- ```dimensionsY```: float, **required**
- ```style```: integer, **required**
- ```comments```: String 
- ```form``` : String, **required**, <user, studio, freelancer>
- ```name``` : String, **required**
- ```telephone``` : integer, <min length: 8, max length: 10>
- ```email``` : String, **required**
- ```city``` : String
- ```certCofepris``` : Boolean
- ```profileImgUrl``` : File
- ```about``` : String
- ```reference``` : File
- ```shedule```: Array
- ```styles```: Array

Shedule array have contain:

- ```dayId``` : integer, **required**
- ```start```: integer, **required**
- ```end ```: integer, **required**

Styles array have contain:

- ```styleId``` : integer, **required**


