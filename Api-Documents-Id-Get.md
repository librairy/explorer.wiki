# Retrieve Document Instance

Details about the [document](https://github.com/epnoi/epnoi/wiki/Resource-Document) identified by the *URI*.

You can define particular search options such as *filtering*, *sorting*, *field selection* and/or *paging*, as described in the [common parameters](https://github.com/epnoi/epnoi/wiki/Api-Common-Parameters) section.

### Request
```txt
GET http://zavijava.dia.fi.upm.es:8888/api/documents/11111111-2222-3333-4444-555555555555
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
```
* curl:
```sh
curl -i -X GET -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" http://zavijava.dia.fi.upm.es:8888/api/documents/11111111-2222-3333-4444-555555555555
```
### Response
```json
200 OK
{
	"name": "Guided Visibility Sampling",
  "language": "en",
  "date": "20060730",
	"rights": "ACM Publishing License Agreement",
	"description": "This research addresses the problem of computing the triangles visible from a region in space."
}
```
