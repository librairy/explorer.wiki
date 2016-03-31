
**epnoi** is a system composed by a loosely-coupled set of [modules](https://github.com/epnoi/epnoi/wiki/Modules) connected by
an [event bus](https://github.com/epnoi/epnoi/wiki/Event-Bus) using standardized data protocols and formats.   

![architecture](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-system.png)

It follows a ***Staged Event-Driven Architecture*** ([SEDA](http://www.eecs.harvard.edu/~mdw/proj/seda/)) that decomposes the flow
into a set of stages connected by queues. When a new research content is published or modified from a remote source, or when someone
upload a new document using the API, a new event is considered in the system to update or to create the relationships between this new
information and the existing one.

Each of these [modules](https://github.com/epnoi/epnoi/wiki/Modules) has specific responsibilities:  
- **[api](https://github.com/epnoi/epnoi/wiki/Module-Api)**: deploy a web interface to allow users to do operations on the system
- **[hoarder](https://github.com/epnoi/epnoi/wiki/Module-Hoarder)**: download documents to be added to the system
- **[harvester](https://github.com/epnoi/epnoi/wiki/Module-Harvester)**: extract text and meta-information from them
- **[learner](https://github.com/epnoi/epnoi/wiki/Module-Learner)**: identify relevant terms and relations as well as create ontologies from the text
- **[modeler](https://github.com/epnoi/epnoi/wiki/Module-Modeler)**: create internal models to represent and categorize them
- **[comparator](https://github.com/epnoi/epnoi/wiki/Module-Comparator)**: measure the similarity between them according to the model created

This content-based recommender system is updated with both gathered and submitted information handling the following
**resources**:

![resources](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-resources.png)


Each of them has several [states](https://github.com/epnoi/epnoi/wiki/Resource-States) and represents the following information:  
- **[source](https://github.com/epnoi/epnoi/wiki/Resource-Source)**: a repository of documents
- **[domain](https://github.com/epnoi/epnoi/wiki/Resource-Domain)**: a logical grouping of documents
- **[document](https://github.com/epnoi/epnoi/wiki/Resource-Document)**: a logic entity that includes meta-information and textual content
- **[item](https://github.com/epnoi/epnoi/wiki/Resource-Item)**: a textual content of a document
- **[part](https://github.com/epnoi/epnoi/wiki/Resource-Part)**: a section of text
- **[topic](https://github.com/epnoi/epnoi/wiki/Resource-Topic)**: a sorted list of the most representative words of a text
- **[relation](https://github.com/epnoi/epnoi/wiki/Resource-Relation)**: an associative or semantic link between two words
- **[word](https://github.com/epnoi/epnoi/wiki/Resource-Word)**: a term, entity or any other textual unit that composes a text
