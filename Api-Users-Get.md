# Retrieve User Collections

List of [users](https://github.com/epnoi/epnoi/wiki/Resource-User) signed up in the system.

You can define particular search options such as *filtering*, *sorting*, *field selection* and/or *paging*, as described in the [common parameters](https://github.com/epnoi/epnoi/wiki/Api-Common-Parameters) section.

### Request
```txt
GET http://zavijava.dia.fi.upm.es:8888/api/users
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
```
* curl:
```sh
curl -i -X GET -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" http://zavijava.dia.fi.upm.es:8888/api/users
```
### Response
```json
200 OK
{
    "users": [
      {
        "uri": "users/11111111-2222-3333-4444-555555555555"
      },
      {
        "uri": "users/11111111-2222-3333-4444-000000000000"
      }
    ]
}
```
