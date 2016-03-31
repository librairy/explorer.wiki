This module is responsible for add, update or remove [documents](https://github.com/epnoi/epnoi/wiki/Resource-Document) as well as its internal [items](https://github.com/epnoi/epnoi/wiki/Resource-Item), from [sources](https://github.com/epnoi/epnoi/wiki/Resource-Document) previously added to the system by the [api](https://github.com/epnoi/epnoi/wiki/Module-Api) module. Thus, it is listening for events published in the [event-bus](https://github.com/epnoi/epnoi/wiki/Event-Bus) with a routing-key that matches with: **source.#**.

Multiple threads are continuously looking for changes in a list of valid [sources](https://github.com/epnoi/epnoi/wiki/Resource-Source). These sources can be remote web services publishing research content under the [OAI](http://www.openarchives.org/OAI/openarchivesprotocol.html) specification or following the Web Feed format (e.g *rss*, *atom*). Also, they can be journal websites such as [Elsevier](http://www.elsevier.com) , [Springer](http://www.springer.com/gp/) or even [Wikipedia](http://www.wikipedia.org). Moreover, anyone can manually publish his/her content by using our [API](https://github.com/epnoi/epnoi/wiki/Api).  

![hoarder](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-hoarder.png)

This module may work in *synchronous* or *asynchronous mode*:

- In **asynchronous mode**, it polls the [source](https://github.com/epnoi/epnoi/wiki/Resource-Source) periodically for new content. When a new resource is detected, it will create a new [document](https://github.com/epnoi/epnoi/wiki/Resource-Document) with that meta-information and will download, if exists, related files. For each file, it will create a new [item](https://github.com/epnoi/epnoi/wiki/Resource-Item) that will be published to the [event-bus](https://github.com/epnoi/epnoi/wiki/Event-Bus) to be processed by the [harvester](https://github.com/epnoi/epnoi/wiki/Module-Harvester) module. This [event-message](https://github.com/epnoi/epnoi/wiki/Event-Bus-Messages) will contain the *uri* of the [document](https://github.com/epnoi/epnoi/wiki/Resource-Document) or the [item](https://github.com/epnoi/epnoi/wiki/Resource-Item), once its reference information has been stored in the internal [storage](https://github.com/epnoi/epnoi/wiki/Storage).
This work mode is typical for [sources](https://github.com/epnoi/epnoi/wiki/Resource-Source) associated to ***publishing services***, e.g. Elsevier, Springer, RSS Server, LAN folders...

- In **synchronous mode**, it only requests the data when the new [source](https://github.com/epnoi/epnoi/wiki/Resource-Source) is added. After that, no more requests are executed on that [source](https://github.com/epnoi/epnoi/wiki/Resource-Source). This work mode is typical for sources associated to ***remote files***, e.g. zip file in Dropbox or LAN folder.


At this stage,  the resource has not been processed yet. For each resource, one [event-message](https://github.com/epnoi/epnoi/wiki/Event-Bus-Messages) was published with the *uri* of the [document](https://github.com/epnoi/epnoi/wiki/Resource-Document), and, zero or more messages, are also published with the *uri* of the [item](https://github.com/epnoi/epnoi/wiki/Resource-Item) associated to the related files of the [document](https://github.com/epnoi/epnoi/wiki/Resource-Document). The first ones are published to the channel, i.e. with routing-key, `document.<action>` and the second ones to `item.<action>`, where [action](https://github.com/epnoi/epnoi/wiki/Resource-Actions) could be `new`, when it was created, `deleted`, when it was removed from the source, or `open`, when it was modified.

#### Master-Slave Mode
When this module is deployed in a cluster, it must operate in a ***server-slave*** way because remote services should only be accessed once in time to avoid get duplicated resources. We need to create a system that is able to coordinate all the instances deployed in the environment, so we use  [Apache Zookeeper](http://zookeeper.apache.org) to get this functionality.  
*"..A simple way of doing leader election with ZooKeeper is to use the SEQUENCE|EPHEMERAL flags when creating znodes that represent "proposals" of clients. The idea is to have a znode, say "/election", such that each znode creates a child znode "/election/guid-n_" with both flags SEQUENCE|EPHEMERAL. With the sequence flag, ZooKeeper automatically appends a sequence number that is greater than any one previously appended to a child of "/election". The process that created the znode with the smallest appended sequence number is the leader. .."* [[zookeeper recipes](http://zookeeper.apache.org/doc/trunk/recipes.html#sc_leaderElection)]  

![hoarder-cluster](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-hoarder-cluster.png)

## Routing-keys

These are the routing-keys from the [event-bus](https://github.com/epnoi/epnoi/wiki/Event-Bus) that this module is listening for or publishing to:

### Listen for
- `source.{new|opened|deleted}`

### Publish to
- `source.{closed}`
- `document.{new|opened}`
- `item.{new}`


## Use-Case

Following the use-case started in the [api](https://github.com/epnoi/epnoi/wiki/Module-Api) module, an event will be received by the **hoarder** module and then it will read the source from the internal storage, and will compose a valid OAI-PMH request for getting the list of resources in that specific time interval.

For each OAI record received, e.g. `oai:oa.upm.es:17`, it will create a new [document](https://github.com/epnoi/epnoi/wiki/Resource-Document) with the received meta-information and will store it in the internal storage. After that, a new event will be published in the channel: `document.new` with the uri: `documents/oa-upm-17`.

The OAI record may contains related files. For each related file, the **hoarder** module will try to download it, e.g. `http://oa.upm.es/17/1/eciencia_upm.pdf`, and will create a new [item](https://github.com/epnoi/epnoi/wiki/Resource-Item) associated to that [document](https://github.com/epnoi/epnoi/wiki/Resource-Document) that includes the local file path where it was downloaded as its *url*.

Finally, for each [item](https://github.com/epnoi/epnoi/wiki/Resource-Item), the module will store it in the internal storage and will publish an event in the channel: `item.new` with the associated uri, .e.g. `items/17-eciencia`.

![hoarder-use-case](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-hoarder-use-case.png)
