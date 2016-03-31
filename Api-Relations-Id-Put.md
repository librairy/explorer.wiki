# Update Relation Instance

Modify the [relation](https://github.com/epnoi/epnoi/wiki/Resource-Relation) information identified by the *URI* by the new one attached to the request.

## Update only one attribute value of entity instance

### Request
```txt
PUT http://zavijava.dia.fi.upm.es:8888/api/relations/11111111-2222-3333-4444-555555555555/describes
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
Content-Type: application/json
{
    "describes": "antonymy"
}
```

* curl:
```sh
curl -i -X PUT -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" -d "{ 'describes': 'antonymy'}" http://zavijava.dia.fi.upm.es:8888/api/relations/11111111-2222-3333-4444-555555555555/describes
```
### Response
```json
200 OK
```

## Update the whole instance

### Request
```txt
PUT http://zavijava.dia.fi.upm.es:8888/api/relations/11111111-2222-3333-4444-555555555555
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
Content-Type: application/json

{
  "type": "associative",
  "describes": "antonymy"
}
```
* curl:
```sh
curl -i -X PUT -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" -d "{  'type': 'associative','describes': 'antonymy'}" http://zavijava.dia.fi.upm.es:8888/api/relations/11111111-2222-3333-4444-555555555555
```
### Response
```json
200 OK
```
