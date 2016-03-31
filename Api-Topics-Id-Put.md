# Update Topic Instance

Modify the [topic](https://github.com/epnoi/epnoi/wiki/Resource-Topic) information identified by the *URI* by the new one attached to the request.

## Update only one attribute value of entity instance

### Request
```txt
PUT http://zavijava.dia.fi.upm.es:8888/api/topics/11111111-2222-3333-4444-555555555555/algorithm
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
Content-Type: application/json
{
    "algorithm": "LSA"
}
```

* curl:
```sh
curl -i -X PUT -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" -d "{ 'algorithm': 'LSA'}" http://zavijava.dia.fi.upm.es:8888/api/topics/11111111-2222-3333-4444-555555555555/algorithm
```
### Response
```json
200 OK
```

## Update the whole instance

### Request
```txt
PUT http://zavijava.dia.fi.upm.es:8888/api/topics/11111111-2222-3333-4444-555555555555
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
Content-Type: application/json

{
  "id": "0",
  "algorithm": "LSA",
  "description": "Topic Model based on LSA"
}
```
* curl:
```sh
curl -i -X PUT -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" -d "{  'id': '0','algorithm': 'LSA',  'description': 'Topic Model based on LSA'}" http://zavijava.dia.fi.upm.es:8888/api/topics/11111111-2222-3333-4444-555555555555
```
### Response
```json
200 OK
```
