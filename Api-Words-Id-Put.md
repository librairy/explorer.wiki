# Update Word Instance

Modify the [word](https://github.com/epnoi/epnoi/wiki/Resource-Word) information identified by the *URI* by the new one attached to the request.

## Update only one attribute value of entity instance

### Request
```txt
PUT http://zavijava.dia.fi.upm.es:8888/api/words/11111111-2222-3333-4444-555555555555/pos
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
Content-Type: application/json
{
    "pos": "adjective"
}
```

* curl:
```sh
curl -i -X PUT -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" -d "{ 'pos': 'adjective'}" http://zavijava.dia.fi.upm.es:8888/api/words/11111111-2222-3333-4444-555555555555/pos
```
### Response
```json
200 OK
```

## Update the whole instance

### Request
```txt
PUT http://zavijava.dia.fi.upm.es:8888/api/words/11111111-2222-3333-4444-555555555555
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
Content-Type: application/json

{
  "value": "home",
  "type": "term",
  "pos": "adjective"
}
```
* curl:
```sh
curl -i -X PUT -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" -d "{  'value': 'home','type': 'term', 'pos': 'adjective'}" http://zavijava.dia.fi.upm.es:8888/api/words/11111111-2222-3333-4444-555555555555
```
### Response
```json
200 OK
```
