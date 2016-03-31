# Update Part Instance

Modify the [part](https://github.com/epnoi/epnoi/wiki/Resource-Part) information identified by the *URI* by the new one attached to the request.

## Update only one attribute value of entity instance

### Request
```txt
PUT http://zavijava.dia.fi.upm.es:8888/api/parts/11111111-2222-3333-4444-555555555555/sense
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
Content-Type: application/json
{
    "sense": "conclusion"
}
```

* curl:
```sh
curl -i -X PUT -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" -d "{ 'sense': 'conclusion'}" http://zavijava.dia.fi.upm.es:8888/api/parts/11111111-2222-3333-4444-555555555555/sense
```
### Response
```json
200 OK
```

## Update the whole instance

### Request
```txt
PUT http://zavijava.dia.fi.upm.es:8888/api/parts/11111111-2222-3333-4444-555555555555
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
Content-Type: application/json

{
  "sense": "conclusion",
  "description": "Evaluation of the results"
}
```
* curl:
```sh
curl -i -X PUT -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" -d "{  'sense': 'conclusion','description': 'Evaluation of the results'}" http://zavijava.dia.fi.upm.es:8888/api/parts/11111111-2222-3333-4444-555555555555
```
### Response
```json
200 OK
```
