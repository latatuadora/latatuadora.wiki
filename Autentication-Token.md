# Autentication Token

To perform any action within the application you need to authenticate,
To authenticate you have to send the header called Authorization with the token you received when you login


If the token is invalid the response will be

```
{messsage: "invalid token"}
```