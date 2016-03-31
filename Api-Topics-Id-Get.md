# Retrieve Topic Instance

Details about the [topic](https://github.com/epnoi/epnoi/wiki/Resource-Topic) identified by the *URI*.

You can define particular search options such as *filtering*, *sorting*, *field selection* and/or *paging*, as described in the [common parameters](https://github.com/epnoi/epnoi/wiki/Api-Common-Parameters) section.

### Request
```txt
GET http://zavijava.dia.fi.upm.es:8888/api/topics/11111111-2222-3333-4444-555555555555
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
```
* curl:
```sh
curl -i -X GET -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" http://zavijava.dia.fi.upm.es:8888/api/topics/11111111-2222-3333-4444-555555555555
```
### Response
```json
200 OK
{
	"id": "0",
  "algorithm": "LDA",
  "description": "Alpha:11.3,Beta=1.1,Iterations=100"
}
```
