# Endpoints

## GET `/generate` - generates the keypair and creates the session
_Parameters:_
* None

_Returns (JSON):_ 
* "id" - session ID
* "message" - status message

Example response:
```json
{  
    "id": "247aaf73-9308-428b-ad9d-ce30726b938d",
    "message": "OK"
}
```

Status codes:
* 200 - OK

## POST `/encrypt` - encrypts the password
_Parameters (JSON):_
* "id" - session ID
* "password" - password for encryption
* "max_uses" - limit number of link uses **(optional)**
* "expiry_hours" - specify amount of hours after which link expires **(optional)**
* "expiry_minutes" - specify amount of minutes after which link expires **(optional)**

Example request:
```json
{
    "id": "247aaf73-9308-428b-ad9d-ce30726b938d",
    "password": "anAwesomePassword",
    "max_uses": 20,
    "expiry_hours": 2,
    "expiry_minutes": 10
}`
```

_Returns (JSON):_
* "message" - status message
* "id" - session ID
* "secret" - encrypted password

Example resposnse:
```json
{
    "id": "247aaf73-9308-428b-ad9d-ce30726b938d",
    "message": "OK",
    "secret": "IZRKkWFKjthPwrjRj7LJmwWKLz3jwWXa/LAohYu0lP1wsrN39kldGjbj2FVyZDKPjvaueRImNh2NL1F6wSb9zZglDssLCIs7c+jxtQ7Z2PFVz7pmGbBtXtsmQBf4w6nN4ESL2a+zip5AkcoN3D9BHOhXUGWjg3WIk2uNKIPGn3o="
}
```

Status codes:
* 200 - "OK"
* 400 - "Bad Request"

Error messages:
* "Key Error: id" - required field "id" not found
* "Key Error: password" - required field "password" not found
* "Incorrect ID" - supplied "id" is incorrect
* "Incorrect usage count" - supplied "max_uses" is incorrect
* "Incorrect expiry time" - Either "expiry_hours" or "expiry_minutes" is incorrect


## POST `/decrypt` - decrypts the password
_Parameters (JSON):_
* "id" - session ID
* "secret" - encrypted password

Example request:
```json
{
    "id": "247aaf73-9308-428b-ad9d-ce30726b938d",
    "secret":  "IZRKkWFKjthPwrjRj7LJmwWKLz3jwWXa/LAohYu0lP1wsrN39kldGjbj2FVyZDKPjvaueRImNh2NL1F6wSb9zZglDssLCIs7c+jxtQ7Z2PFVz7pmGbBtXtsmQBf4w6nN4ESL2a+zip5AkcoN3D9BHOhXUGWjg3WIk2uNKIPGn3o="
}
```
_Returns (JSON):_
* "message" - status message
* "password" - decrypted password

Example response: 
```json
{
    "message": "OK",
    "password": "anAwesomePassword"
}
```

Status codes:
* 200 - "OK"
* 400 - "Bad Request"

Error messages:
* "Key Error: id" - required field "id" not found
* "Key Error: secret" - required field "secret" not found
* "Incorrect ID or the link has expired" - supplied "id" is 
either incorrect or has expired
* "Incorrect secret" - supplied "secret" is incorrect