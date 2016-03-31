
***epnoi API*** provides programmatic access to functionality and content of the system. Version 1 of the API provides an initial set of functionalities to add `sources`, group `documents` in `domains` and extract useful information such as: `topics`, `terms`, `relations` and `entities` from them.   

The API is both a **WS-REST** following the *Hypermedia As The Engine Of Application State* (HATEOAS) principle and a **Graph Query** interface. Currently, the return format used for all the endpoints is [JSON](http://json.org).  

From the web-service point of view, it is an API that follows the Representational State Transfer (REST) style. As you know, it is a stateless service so you need to include credentials for every secure request to the service. To avoid this continuous exchange of sensitive information, we have adopted the protocol flow proposed by [OAuth](https://tools.ietf.org/html/draft-ietf-oauth-v2-31) considering the *epnoi* service as *Authorization* and *Resource Server*.

Some details about resources and operations are presented below. However, if you are impatient ( like me ) , you can follow this [4-steps-guide](https://github.com/epnoi/epnoi/wiki/Api-4steps) to start exploring a group of documents.

![resources](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-resources.png)

## Endpoints

You directly can see our list of [common searches](https://github.com/epnoi/epnoi/wiki/Api-Common-Searches) with examples using this API.

![paper](https://dl.dropboxusercontent.com/u/299257/epnoi/images/paper-to-resources.png)

### Users
First of all, you have to sign-up in the system creating a `User` with your personal information (*username* and *password*).

![users](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-users.png)

After that, you will receive as response a valid *token* associated to your credentials. As from now, you can operate only including that ***token*** in the Authorization HTTP header for each request.

- [`GET` users/](https://github.com/epnoi/epnoi/wiki/Api-Users-Get): *retrieve user collections*
- [`GET` users/{id}](https://github.com/epnoi/epnoi/wiki/Api-Users-Id-Get): *retrieve user instance*
- [`PUT` users/{id}](https://github.com/epnoi/epnoi/wiki/Api-Users-Id-Put): *update user information*
- [`POST` users/](https://github.com/epnoi/epnoi/wiki/Api-Users-Post): *create user instance*
- [`DELETE` users/{id}](https://github.com/epnoi/epnoi/wiki/Api-Users-Id-Delete): *remove user instance*



### Sources
A [Source](https://github.com/epnoi/epnoi/wiki/Resource-Source) may be a folder, a compressed file, a OAI-PMH server or a RSS server
- [`GET` sources](https://github.com/epnoi/epnoi/wiki/Api-Sources-Get): *retrieve source collections*
- [`GET` sources/{id}](https://github.com/epnoi/epnoi/wiki/Api-Sources-Id-Get): *retrieve source instance*
- [`PUT` sources/{id}](https://github.com/epnoi/epnoi/wiki/Api-Sources-Id-Put): *update source instance*
- [`POST` sources/](https://github.com/epnoi/epnoi/wiki/Api-Sources-Post): *create source instance*
- [`DELETE` sources](https://github.com/epnoi/epnoi/wiki/Api-Sources-Delete): *remove source collections*
- [`DELETE` sources/{id}](https://github.com/epnoi/epnoi/wiki/Api-Sources-Id-Delete): *remove source instance*


### Domains
A [Domain](https://github.com/epnoi/epnoi/wiki/Resource-Domain) is a group of [Documents](https://github.com/epnoi/epnoi/wiki/Resource-Document)
- [`GET` domains](https://github.com/epnoi/epnoi/wiki/Api-Domains-Get): *retrieve domain collections*
- [`GET` domains/{id}](https://github.com/epnoi/epnoi/wiki/Api-Domains-Id-Get): *retrieve domain instance*
- [`PUT` domains/{id}](https://github.com/epnoi/epnoi/wiki/Api-Domains-Id-Put): *update domain instance*
- [`POST` domains/](https://github.com/epnoi/epnoi/wiki/Api-Domains-Post): *create domain instance*
- [`DELETE` domains](https://github.com/epnoi/epnoi/wiki/Api-Domains-Delete): *remove domain collections*
- [`DELETE` domains/{id}](https://github.com/epnoi/epnoi/wiki/Api-Domains-Id-Delete): *remove domain instance*

### Documents
A [Document](https://github.com/epnoi/epnoi/wiki/Resource-Document) is a resource with text, images and so on.
- [`GET` documents](https://github.com/epnoi/epnoi/wiki/Api-Documents-Get): *retrieve document collections*
- [`GET` documents/{id}](https://github.com/epnoi/epnoi/wiki/Api-Documents-Id-Get): *retrieve document instance*
- [`PUT` documents/{id}](https://github.com/epnoi/epnoi/wiki/Api-Documents-Id-Put): *update document instance*
- [`POST` documents](https://github.com/epnoi/epnoi/wiki/Api-Documents-Post): *create document instance*
- [`DELETE` documents](https://github.com/epnoi/epnoi/wiki/Api-Documents-Delete): *remove document collections*
- [`DELETE` documents/{id}](https://github.com/epnoi/epnoi/wiki/Api-Documents-Id-Delete): *remove document instance*

### Items
An [Item](https://github.com/epnoi/epnoi/wiki/Resource-Item) is a text or an image of a [Document](https://github.com/epnoi/epnoi/wiki/Resource-Document).
- [`GET` items](https://github.com/epnoi/epnoi/wiki/Api-Items-Get): *retrieve item collections*
- [`GET` items/{id}](https://github.com/epnoi/epnoi/wiki/Api-Items-Id-Get): *retrieve item instance*
- [`PUT` items/{id}](https://github.com/epnoi/epnoi/wiki/Api-Items-Id-Put): *update item instance*
- [`POST` items](https://github.com/epnoi/epnoi/wiki/Api-Items-Post): *create item instance*
- [`DELETE` items](https://github.com/epnoi/epnoi/wiki/Api-Items-Delete): *remove item collections*
- [`DELETE` items/{id}](https://github.com/epnoi/epnoi/wiki/Api-Items-Id-Delete): *remove item instance*

### Topics
A [Topic](https://github.com/epnoi/epnoi/wiki/Resource-Topic) is a set of [words](https://github.com/epnoi/epnoi/wiki/Resource-Word) related in a [domain](https://github.com/epnoi/epnoi/wiki/Resource-Domain)
- [`GET` topics](https://github.com/epnoi/epnoi/wiki/Api-Topics-Get): *retrieve topic collections*
- [`GET` topics/{id}](https://github.com/epnoi/epnoi/wiki/Api-Topics-Id-Get): *retrieve topic instance*
- [`PUT` topics/{id}](https://github.com/epnoi/epnoi/wiki/Api-Topics-Id-Put): *update topic instance*
- [`POST` topics](https://github.com/epnoi/epnoi/wiki/Api-Topics-Post): *create topic instance*
- [`DELETE` topics](https://github.com/epnoi/epnoi/wiki/Api-Topics-Delete): *remove topic collections*
- [`DELETE` topics/{id}](https://github.com/epnoi/epnoi/wiki/Api-Topics-Id-Delete): *remove topic instance*

### Parts
A [Part](https://github.com/epnoi/epnoi/wiki/Resource-Part) is an abstract division of a [Item](https://github.com/epnoi/epnoi/wiki/Resource-Item)
- [`GET` parts](https://github.com/epnoi/epnoi/wiki/Api-Parts-Get): *retrieve part collections*
- [`GET` parts/{id}](https://github.com/epnoi/epnoi/wiki/Api-Parts-Id-Get): *retrieve part instance*
- [`PUT` parts/{id}](https://github.com/epnoi/epnoi/wiki/Api-Parts-Id-Put): *update part instance*
- [`POST` parts](https://github.com/epnoi/epnoi/wiki/Api-Parts-Post): *create part instance*
- [`DELETE` parts](https://github.com/epnoi/epnoi/wiki/Api-Parts-Delete): *remove part collections*
- [`DELETE` parts/{id}](https://github.com/epnoi/epnoi/wiki/Api-Parts-Id-Delete): *remove part instance*

### Words
A [Word](https://github.com/epnoi/epnoi/wiki/Resource-Word) is the smallest unit of a [Part](https://github.com/epnoi/epnoi/wiki/Resource-Part). It can be a [Term](https://github.com/epnoi/epnoi/wiki/Resource-Word) or an [Entity](https://github.com/epnoi/epnoi/wiki/Resource-Word).
- [`GET` words](https://github.com/epnoi/epnoi/wiki/Api-Words-Get): *retrieve word collections*
- [`GET` words/{id}](https://github.com/epnoi/epnoi/wiki/Api-Words-Id-Get): *retrieve word instance*
- [`PUT` words/{id}](https://github.com/epnoi/epnoi/wiki/Api-Words-Id-Put): *update word instance*
- [`POST` words](https://github.com/epnoi/epnoi/wiki/Api-Words-Post): *create word instance*
- [`DELETE` words](https://github.com/epnoi/epnoi/wiki/Api-Words-Delete): *remove word collections*
- [`DELETE` words/{id}](https://github.com/epnoi/epnoi/wiki/Api-Words-Id-Delete): *remove word instance*

### Relations
A relation is a connection between [Entities](https://github.com/epnoi/epnoi/wiki/Resource-Word) or [Terms](https://github.com/epnoi/epnoi/wiki/Resource-Word). So, it can be a *Semantic Relation* between `Terms` or an *Associative Relation* between `Entities`
- [`GET` relations](https://github.com/epnoi/epnoi/wiki/Api-Relations-Get): *retrieve relation collections*
- [`GET` relations/{id}](https://github.com/epnoi/epnoi/wiki/Api-Relations-Id-Get): *retrieve relation instance*
- [`PUT` relations/{id}](https://github.com/epnoi/epnoi/wiki/Api-Relations-Id-Put): *update relation instance*
- [`POST` relations](https://github.com/epnoi/epnoi/wiki/Api-Relations-Post): *create relation instance*
- [`DELETE` relations](https://github.com/epnoi/epnoi/wiki/Api-Relations-Delete): *remove relation collections*
- [`DELETE` relations/{id}](https://github.com/epnoi/epnoi/wiki/Api-Relations-Id-Delete): *remove relation instance*
