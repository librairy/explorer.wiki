# Remove Document Collections

Remove the list of [documents](https://github.com/epnoi/epnoi/wiki/Resource-Document) recorded in the system.

### Request
```txt
DELETE http://zavijava.dia.fi.upm.es:8888/api/documents
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
```

* curl:
```sh
curl -i -X PUT -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" http://zavijava.dia.fi.upm.es:8888/api/documents
```
### Response
```json
200 OK
```
