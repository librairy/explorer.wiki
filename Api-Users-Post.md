# Create User Instance

A new [user](https://github.com/epnoi/epnoi/wiki/Resource-User) will be created. The only information required is: **email**. Optionally, you can also include your **name**, **surname** and **orcid**.

If all went well, a response containing the **authorization token** (UUID objects according to [RFC 4122](https://tools.ietf.org/html/rfc4122.html)) and the **URI of the user** will be answered.

### Request
```txt
POST http://zavijava.dia.fi.upm.es:8888/api/users/
Content-Type: application/json
{
    "name": "François",
    "surname": "Sautereau",
    "email": "fsautereau@fs.com",
    "orcid": "1111-2222-3333-4444"
}
```
* curl:
```sh
curl -i -X POST -d "{ 'email': 'fsautereau@fs.com'}" http://zavijava.dia.fi.upm.es:8888/api/users
```
### Response
```json
201 Created
{
    "token": "70b88ce0-9cb8-23e5-62dd-0002a4d3c52c",
    "uri": "users/11111111-2222-3333-4444-555555555555"
}
```
