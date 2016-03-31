# Remove Source Collections

Remove the list of [sources](https://github.com/epnoi/epnoi/wiki/Resource-User) recorded in the system.

### Request
```txt
DELETE http://zavijava.dia.fi.upm.es:8888/api/sources
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
```

* curl:
```sh
curl -i -X PUT -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" http://zavijava.dia.fi.upm.es:8888/api/sources
```
### Response
```json
200 OK
```
