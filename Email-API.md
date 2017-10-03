## Sending an email

To send and email with custom content, send a `POST` request to `/email` containing the following parameters:

```JSON
{
  "model":"Este es un email",
  "from":"dylan@blick.mx",
  "to":"dyll240719@gmail.com",
  "subject":"Testing dynamic emails :)"
}
```