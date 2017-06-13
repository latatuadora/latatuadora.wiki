# Autentication Token

To perform any action within the application you need to authenticate,
To authenticate you have to send a HTTP Header called `Authorization` with the token you received when you login.

## Syntax

```
Authorization:{ token: <token> }
```

If the token is invalid the response will be

```
{message: "invalid token"}
```


If the token is valid the requested action will be executed.