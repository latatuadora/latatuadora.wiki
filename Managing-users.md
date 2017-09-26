# Managing users

## Editing users
To edit a user, simply send a PUT request to `/edit` containing the data to be modified as well as two additional fields, one containing the user id (under the key `id`) and `form` containing a string indicating what kind of user is being edited.