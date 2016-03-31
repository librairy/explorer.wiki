# Update Document Instance

Modify the [document](https://github.com/epnoi/epnoi/wiki/Resource-Document) information identified by the *URI* by the new one attached to the request.

## Update only one attribute value of entity instance

### Request
```txt
PUT http://zavijava.dia.fi.upm.es:8888/api/documents/11111111-2222-3333-4444-555555555555/date
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
Content-Type: application/json
{
    "date": "20070129"
}
```

* curl:
```sh
curl -i -X PUT -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" -d "{ 'date': '20070129'}" http://zavijava.dia.fi.upm.es:8888/api/documents/11111111-2222-3333-4444-555555555555/date
```
### Response
```json
200 OK
```

## Update the whole instance

### Request
```txt
PUT http://zavijava.dia.fi.upm.es:8888/api/documents/11111111-2222-3333-4444-555555555555
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
Content-Type: application/json

{
  "name": "Guided Visibility Sampling",
  "language": "en",
  "date": "20060730"
}
```
* curl:
```sh
curl -i -X PUT -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" -d "{  'name': 'Guided Visibility Sampling', 'language': 'en',  'date': '20060730'}" http://zavijava.dia.fi.upm.es:8888/api/documents/11111111-2222-3333-4444-555555555555
```
### Response
```json
200 OK
```
