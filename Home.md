# Tallerify App Server REST API

#### `GET` /tracks/$id

Response:
``` json
{
  "trackId": 123456,
  "url": "http://tallerify.com/tracks/moonlight.mp3"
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