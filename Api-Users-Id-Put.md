# Update User Instance

Modify the [user](https://github.com/epnoi/epnoi/wiki/Resource-User) information identified by the *URI* by the new one attached to the request.

## Update only one attribute value of entity instance

### Request
```txt
PUT http://zavijava.dia.fi.upm.es:8888/api/users/11111111-2222-3333-4444-555555555555/orcid
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
Content-Type: application/json
{
    "orcid": "1111-2222-3333-3434"
}
```

* curl:
```sh
curl -i -X PUT -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" -d "{ 'orcid': '1111-2222-3333-3434'}" http://zavijava.dia.fi.upm.es:8888/api/users/11111111-2222-3333-4444-555555555555/orcid
```
### Response
```json
200 OK
{
    "name": "François",
    "surname": "Sautereau",
    "email": "fsautereau@fs.com",
    "orcid": "1111-2222-3333-3434"
}
```

## Update the whole instance

### Request
```txt
PUT http://zavijava.dia.fi.upm.es:8888/api/users/11111111-2222-3333-4444-555555555555
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
Content-Type: application/json

{
    "email": "fsautereau@fs.com",
    "orcid": "1111-2222-3333-5555"
}
```
* curl:
```sh
curl -i -X PUT -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" -d "{ 'email': 'fsautereau@fs.com','orcid': '1111-2222-3333-5555'}" http://zavijava.dia.fi.upm.es:8888/api/users/11111111-2222-3333-4444-555555555555
```
### Response
```json
200 OK
{
    "email": "fsautereau@fs.com",
    "orcid": "1111-2222-3333-5555"
}
```
