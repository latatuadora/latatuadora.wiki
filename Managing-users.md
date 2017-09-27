# Managing users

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
  "form":"freelancer",
  "id":"int",
  "name":"string",
  "avatarUrl":"string",
  "bio":"string"
}
```