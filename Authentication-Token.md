# Authentication Token

To perform any action within the application you need to authenticate,
To authenticate you have to send a HTTP Header called `X-Authorization` with the token you received when you login.

The Token expires in 7 days from the moment of creation.

## Syntax

```
X-Authorization: <token> 
```

If the token is invalid the status code will be 403 and the response will be:

```
{"message": "invalid token"}
```
If the token is expired the status code will be 403 andthe response will be:

```
{"message": "jwt expired"}
```
If the token belongs to a type of user that is not allowed the requested action the status code will be 403 and the response will bee:

```
{"message": "This User Type not permitted to perform this action."}
```

If the header is not sent the status code will be 403 and the response will bee:

```
{"message": "You are not permitted to perform this action."}
```

If the token is valid the requested action will be executed.