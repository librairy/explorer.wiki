# Remove Topic Instance

Delete the [topic](https://github.com/epnoi/epnoi/wiki/Resource-Topic) identified by the *URI*.

### Request
```txt
DELETE http://zavijava.dia.fi.upm.es:8888/api/topics/11111111-2222-3333-4444-555555555555
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
```
* curl:
```sh
curl -i -X DELETE -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c"  http://zavijava.dia.fi.upm.es:8888/api/topics/11111111-2222-3333-4444-555555555555
```
### Response
```json
200 OK
```
