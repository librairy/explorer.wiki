# Remove Item Collections

Remove the list of [items](https://github.com/epnoi/epnoi/wiki/Resource-Item) recorded in the system.

### Request
```txt
DELETE http://zavijava.dia.fi.upm.es:8888/api/items
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
```

* curl:
```sh
curl -i -X PUT -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" http://zavijava.dia.fi.upm.es:8888/api/items
```
### Response
```json
200 OK
```
