# Update Source Instance

Modify the [source](https://github.com/epnoi/epnoi/wiki/Resource-User) information identified by the *URI* by the new one attached to the request.

## Update only one attribute value of entity instance

### Request
```txt
PUT http://zavijava.dia.fi.upm.es:8888/api/sources/11111111-2222-3333-4444-555555555555/name
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
Content-Type: application/json
{
    "name": "my-new-name"
}
```

* curl:
```sh
curl -i -X PUT -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" -d "{ 'name': 'my-new-name'}" http://zavijava.dia.fi.upm.es:8888/api/sources/11111111-2222-3333-4444-555555555555/name
```
### Response
```json
200 OK
```

## Update the whole instance

### Request
```txt
PUT http://zavijava.dia.fi.upm.es:8888/api/sources/11111111-2222-3333-4444-555555555555
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
Content-Type: application/json

{
    "name": "new-name",
    "url": "oaipmh://oa.upm.es/oai2"
}
```
* curl:
```sh
curl -i -X PUT -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" -d "{ 'name': 'new-name','url': 'oaipmh://oa.upm.es/oai2'}" http://zavijava.dia.fi.upm.es:8888/api/sources/11111111-2222-3333-4444-555555555555
```
### Response
```json
200 OK
```
