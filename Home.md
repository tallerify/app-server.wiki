# Tallerify App Server REST API

#### `GET` /ping

Response:
``` json
{
  "ping": "pong"
}
```

#### `GET` /tracks/$id

Response:
``` json
{
  "trackId": 123456,
  "url": "http://tallerify.com/tracks/moonlight.mp3"
}
```

#### `POST` /tracks

Expected params:
* Multipart mp3 file

Response:
``` json
{
  "trackId": 1234567890
}
```