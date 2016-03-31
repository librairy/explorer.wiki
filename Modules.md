
![architecture](https://dl.dropboxusercontent.com/u/299257/epnoi/images/epnoi-system.png)

Actually, **epnoi** is composed by the following modules :
- **[api](https://github.com/epnoi/epnoi/wiki/Module-Api)**: deploy a web interface to allow users to do operations on the system
- **[hoarder](https://github.com/epnoi/epnoi/wiki/Module-Hoarder)**: download documents to be added to the system
- **[harvester](https://github.com/epnoi/epnoi/wiki/Module-Harvester)**: extract text and meta-information from them
- **[learner](https://github.com/epnoi/epnoi/wiki/Module-Learner)**: identify relevant terms and relations as well as create ontologies from the text
- **[modeler](https://github.com/epnoi/epnoi/wiki/Module-Modeler)**: create internal models to represent and categorize them
- **[comparator](https://github.com/epnoi/epnoi/wiki/Module-Comparator)**: measure the similarity between them according to the model created

Each of them has a different purpose and works on parallel with the rest.
