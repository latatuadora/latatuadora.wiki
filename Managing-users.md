# Managing users

## Getting single users
To query a users data, simply send a GET request to `/user/get` containing the user-to-get email. Example:
```JSON
{
  "email":"string"
}
```

## Editing users
To edit a user, simply send a PUT request to `/edit` containing the data to be modified as well as two additional fields, one containing the user id (under the key `id`) and `form` containing a string indicating what kind of user is being edited. Following there is a list of JSON examples as to what data a request would contain:

* User: 
```JSON
{
  "form":"user",
  "id":"int",
  "name":"string",
  "email":"string",
  "password":"string",
  "telephone":"string",
  "userType":"int"
}
```

* Studio: 
```JSON
{
  "form":"studio",
  "id":"int",
  "name":"string",
  "email":"string",
  "password":"string",
  "telephone":"string"
}
```

* Freelancer: 
```JSON
{
  "form":"freelancer",
  "id":"int",
  "name":"string",
  "email":"string",
  "password":"string",
  "telephone":"string",
  "userType":"int"
}
```

* Artist: 
```JSON
{
  "form":"artist",
  "id":"int",
  "name":"string",
  "avatarUrl":"string",
  "bio":"string"
}
```

## Getting paid, unexpired freelancers or studios

To get an array containing users whose type is either freelancer or studio, whose memberships are unexpired and paid, simply send a `GET` request to these endpoints `/freelancer/paid`, `/studio/paid`.

## Getting nearby freelancers or studios

To get an array containing users whose type is either freelancer or studio, whose locations are nearby to the specified, simply send a `GET` request to these endpoints `/freelancer/nearby`, `/studio/nearby` containing a parameters as follows `?long=x&lat=y`.