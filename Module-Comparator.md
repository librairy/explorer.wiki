This module obtains the most similar resources of a [document](https://github.com/epnoi/epnoi/wiki/Resource-Document), [item](https://github.com/epnoi/epnoi/wiki/Resource-Item), [part](https://github.com/epnoi/epnoi/wiki/Resource-Part) and [word](https://github.com/epnoi/epnoi/wiki/Resource-Word), in a recently analyzed [domain](https://github.com/epnoi/epnoi/wiki/Resource-Domain).

A threshold value is set to define when two resources are considered similar.

![comparator](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-comparator.png)

When a [domain](https://github.com/epnoi/epnoi/wiki/Resource-Domain) is analyzed, it implies that new [models](https://github.com/epnoi/epnoi/wiki/Resource-Model) are built for each representational level, i.e. [document](https://github.com/epnoi/epnoi/wiki/Resource-Document), [item](https://github.com/epnoi/epnoi/wiki/Resource-Item), [part](https://github.com/epnoi/epnoi/wiki/Resource-Part) and [word](https://github.com/epnoi/epnoi/wiki/Resource-Word). Thus, this module will use these models to measure the similarity value among resources at the same representational level and will create networks of similar resources for each domain.

## Routing-keys

These are the routing-keys from the [event-bus](https://github.com/epnoi/epnoi/wiki/Event-Bus) that this module is listening for or publishing to:

### Listen for
- `domain.{analyzed}`

### Publish to
- `document.{analyzed}`
- `item.{analyzed}`
- `part.{analyzed}`
- `word.{analyzed}`


## Use-Case

When a new event-message is published in the `domain.analyzed` channel, this module will read the built models for each resource in that domain ( i.e. document, item, part and word) and will use it to calculate the similarity measure between them.

Once the measure is obtained for each resource, it will publish an event-message in the appropriate channel, i.e. `document.analyzed`, or `item.analyzed`, or `part.analyzed` or `word.analyzed`.

![comparator-use-case](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-comparator-use-case.png)
