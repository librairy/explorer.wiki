# Create Word Instance

A new [word](https://github.com/epnoi/epnoi/wiki/Resource-Word) will be created.

### Request
```txt
POST http://zavijava.dia.fi.upm.es:8888/api/words/
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
Content-Type: application/json
{
  "value": "image",
  "type": "term",
  "pos": "noun"
}
```
* curl:
```sh
curl -i -X POST -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" -d "{'value': 'image','type': 'term', 'pos': 'noun'}" http://zavijava.dia.fi.upm.es:8888/api/words
```
### Response
```json
202 Accepted
{
    "uri": "words/11111111-2222-3333-4444-555555555555"
}
```
