# Create Item Instance

A new [item](https://github.com/epnoi/epnoi/wiki/Resource-Item) will be created.

### Request
```txt
POST http://zavijava.dia.fi.upm.es:8888/api/items/
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
Content-Type: application/json
{
  "title": "Guided Visibility Sampling",
  "format": "pdf",
  "date": "20060730",
  "description": "Journal Paper with Conference Talk"
}
```
* curl:
```sh
curl -i -X POST -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" -d "{'title': 'Guided Visibility Sampling','format': 'pdf','date': '20060730','description': 'Journal Paper with Conference Talk'}" http://zavijava.dia.fi.upm.es:8888/api/items
```
### Response
```json
202 Accepted
{
    "uri": "items/11111111-2222-3333-4444-555555555555"
}
```
