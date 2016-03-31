# Create Source Instance

A new [source](https://github.com/epnoi/epnoi/wiki/Resource-Source) will be created. The only information required from the user is the **url** of the source.

These are some request examples:
- A **OAI-PMH repository**:
```json
{
    "url": "oaipmh://oa.upm.es/perl/oai2"
}
```
- A **RSS feed**:
```json
{
    "url": "rss://rss.slashdot.org/Slashdot/slashdot"
}
```
- A **ZIP file** from DropBox:
```json
{
    "url": "https://dl.dropboxusercontent.com/u/132555/library/papers.zip"
}
```

Once the request is accepted by the [API](https://github.com/epnoi/epnoi/wiki/Module-Api) module, a HTTP 202 response will be answered indicating that the instruction was accepted and the resource was marked for the creation (more details [here](https://github.com/epnoi/epnoi/wiki/Module-Api)).

An internal event-message is sent to routing-key **source.new** to publish this action and both the [Harvester](https://github.com/epnoi/epnoi/wiki/Module-Harvester) and the [Hoarder](https://github.com/epnoi/epnoi/wiki/Module-Hoarder) module, which are listening for that type of events, will start to make the related operations.

![event-source-new](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-event-source-new.png)

### Request
```txt
POST http://zavijava.dia.fi.upm.es:8888/api/sources/
HEADER:
  Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c
Content-Type: application/json
{
    "url": "oaipmh://oa.upm.es/perl/oai2"
}
```
* curl:
```sh
curl -i -X POST -H "Authorization: 70b88ce0-9cb8-23e5-62dd-0002a4d3c52c" -d "{ 'url': 'oaipmh://oa.upm.es/perl/oai2'}" http://zavijava.dia.fi.upm.es:8888/api/sources
```
### Response
```json
202 Accepted
{
    "uri": "sources/11111111-2222-3333-4444-555555555555"
}
```
