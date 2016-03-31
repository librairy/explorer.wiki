# Create Topic Instance

A new [topic](https://github.com/epnoi/epnoi/wiki/Resource-Topic) will be created.

### Request
```txt
POST http://zavijava.dia.fi.upm.es:8888/api/topics/
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
Content-Type: application/json
{
  "id": "0",
  "algorithm": "LDA",
  "description": "Alpha=11.1,Beta=1.1,Iterations=100"
}
```
* curl:
```sh
curl -i -X POST -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" -d "{'id': '0','algorithm': 'LDA','description': 'Alpha=11.1,Beta=1.1,Iterations=100'}" http://zavijava.dia.fi.upm.es:8888/api/topics
```
### Response
```json
202 Accepted
{
    "uri": "topics/11111111-2222-3333-4444-555555555555"
}
```
