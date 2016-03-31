This module extracts [terms](https://github.com/epnoi/epnoi/wiki/Resource-Word) and [relations](https://github.com/epnoi/epnoi/wiki/Resource-Relation) ( i.e. *hypernym*, *mereology* and *domain* relations) from the [documents](https://github.com/epnoi/epnoi/wiki/Resource-Documents) to create a lexicalized ontology for that  [domain](https://github.com/epnoi/epnoi/wiki/Resource-Domain).

![learner](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-learner.png)

It uses the [Natural Language Processing (NLP)](https://github.com/epnoi/epnoi/wiki/Service-NLP) service to perform extra annotation tasks, not previously executed by the [harvester](https://github.com/epnoi/epnoi/wiki/Module-Harvester) module, e.g *dependency tagging*, and the [Knowledge-Base](https://github.com/epnoi/epnoi/wiki/Service-Knowledge-Base) service, which was previously trained using a large domain‐independent corpus of text and one or more knowledge bases.


## Routing-keys

These are the routing-keys from the [event-bus](https://github.com/epnoi/epnoi/wiki/Event-Bus) that this module is listening for or publishing to:

### Listen for
- `domain.{closed}`

### Publish to
- `relation.{new|opened|closed|analyzed}`
- `word.{new|opened|closed|analyzed}`

## Use-Case

When a new notification has been received in the `domain.closed` channel, this module will read all the documents in that domain to extract terms and relations, and to build a taxonomy from them. For each entity recognized, it will publish a new event-message to the `word.closed` or to the `word.new` channel, depending on they are the same word or a composition of words.

After that, it will gather all the relevant information about the text using the NLP service and the Knowledge-Base service to conclude what is the type of relation that exists, or not, between two terms. For each new relation discovered, a new event-message to `relation.new` or `relation.closed` channel will be published.

![learner-use-case](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-learner-use-case.png)
